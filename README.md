#!/usr/bin/env python3
# scripts/etl_chat.py
import re
import csv
from datetime import datetime
from dateutil import parser as dateparser
import pandas as pd
from tqdm import tqdm

# ---------- Configurações ----------
INPUT_FILE = "data/raw_chat.txt"
OUTPUT_FILE = "data/sample.csv"
DATE_FORMAT_OUT = "%Y-%m-%d"
DATETIME_COL = "datetime"

# Mapeamento de palavras-chave para temas (ajuste conforme necessidade)
THEME_KEYWORDS = {
    "pagamento": ["salário", "salario", "vale", "vale-alimentação", "vale alimentação", "pix", "holerite", "holerites", "pagamento"],
    "folha_ponto": ["folha de ponto", "ponto", "folha", "relatório de atividades", "relatorio de atividades", "frequência", "frequencia"],
    "atestados": ["atestado", "CID", "cid", "atestados", "afastamento", "licença", "licenca"],
    "desligamento": ["demissão", "desligamento", "pedido de demissão", "pedido de desligamento"],
    "crachas": ["crachá", "crachas", "crachá", "crachas", "identificação"],
    "processo_seletivo": ["processo seletivo", "seletivo", "edital", "vagas"],
    "diarias": ["diária", "diarias", "ajuda de custo", "pernoite", "diaria"],
    "epis": ["EPI", "EPIs", "tamanhos", "uniforme"],
    "outro": []
}

# Padrões para anonimização (LGPD)
RE_PATTERNS = {
    "cpf": re.compile(r"\b\d{3}\.?\d{3}\.?\d{3}-?\d{2}\b"),
    "phone": re.compile(r"\+?\d{2}\s?\(?\d{2,3}\)?[\s-]?\d{4,5}[-\s]?\d{4}"),
    "email": re.compile(r"[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+"),
    "cid": re.compile(r"\b[A-Z]\d{1,2}\.?\d\b", flags=re.IGNORECASE),
    "contract": re.compile(r"\bconvênio\b|\bcontrato\b|\bcontrato de gestão\b", flags=re.IGNORECASE)
}

# Regex para linhas com timestamp no formato WhatsApp export
LINE_RE = re.compile(r'^\[(\d{1,2}/\d{1,2}/\d{4}),\s*(\d{2}:\d{2}:\d{2})\]\s*(.+?):\s*(.*)$')

# ---------- Funções utilitárias ----------
def anonymize_text(text: str) -> str:
    t = text
    t = RE_PATTERNS["cpf"].sub("[CPF_REMOVIDO]", t)
    t = RE_PATTERNS["phone"].sub("[TELEFONE_REMOVIDO]", t)
    t = RE_PATTERNS["email"].sub("[EMAIL_REMOVIDO]", t)
    t = RE_PATTERNS["cid"].sub("[CID_REMOVIDO]", t)
    return t

def classify_theme(text: str):
    txt = text.lower()
    for theme, keywords in THEME_KEYWORDS.items():
        for kw in keywords:
            if kw.lower() in txt:
                return theme
    return "outro"

def extract_office(text: str):
    # heurística simples: procura por "DSEI" ou "escritório" seguido de nome
    m = re.search(r'\b(DSEI|Dsei|escritório|escritorio|ESCRITÓRIO)\b[^\n,.:;-]{0,60}', text, flags=re.IGNORECASE)
    if m:
        return m.group(0).strip()
    # procura por nomes conhecidos (adapte lista conforme realidade)
    known = ["Rio Branco", "Alto Rio Juruá", "Fortaleza", "Cuiabá", "Litoral Sul", "LSUL"]
    for k in known:
        if k.lower() in text.lower():
            return k
    return ""

# ---------- Parser do arquivo ----------
def parse_chat_file(path):
    messages = []
    with open(path, "r", encoding="utf-8") as f:
        current = None
        for raw_line in f:
            line = raw_line.strip("\n")
            if not line:
                continue
            m = LINE_RE.match(line)
            if m:
                # nova mensagem
                date_s, time_s, author, msg = m.groups()
                try:
                    dt = datetime.strptime(f"{date_s} {time_s}", "%d/%m/%Y %H:%M:%S")
                except Exception:
                    # fallback para dateutil
                    dt = dateparser.parse(f"{date_s} {time_s}", dayfirst=True)
                if current:
                    messages.append(current)
                current = {
                    "datetime": dt,
                    "date": dt.date().isoformat(),
                    "time": dt.time().isoformat(),
                    "author": author.strip(),
                    "raw_message": msg.strip()
                }
            else:
                # linha de continuação da mensagem anterior
                if current:
                    current["raw_message"] += "\n" + line.strip()
                else:
                    # linha inicial sem timestamp: ignorar ou armazenar como meta
                    continue
        if current:
            messages.append(current)
    return messages

# ---------- Transformações e export ----------
def transform_and_export(messages, out_csv):
    rows = []
    for m in tqdm(messages, desc="Transformando mensagens"):
        raw = m["raw_message"]
        anon = anonymize_text(raw)
        theme = classify_theme(raw)
        office = extract_office(raw + " " + m["author"])
        row = {
            "datetime": m["datetime"].isoformat(sep=" "),
            "date": m["date"],
            "time": m["time"],
            "author": m["author"],
            "office": office,
            "theme": theme,
            "raw_message": raw,
            "anonymized_message": anon
        }
        rows.append(row)
    df = pd.DataFrame(rows)
    df.to_csv(out_csv, index=False, quoting=csv.QUOTE_ALL)
    return df

# ---------- Main ----------
def main():
    print("Lendo arquivo:", INPUT_FILE)
    messages = parse_chat_file(INPUT_FILE)
    print(f"Mensagens detectadas: {len(messages)}")
    df = transform_and_export(messages, OUTPUT_FILE)
    print("Arquivo gerado:", OUTPUT_FILE)
    print(df.head(5).to_string(index=False))

if __name__ == "__main__":
    main()
