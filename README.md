!pip install pdfplumber pandas openpyxl ipywidgets

import pdfplumberimport pandas as pdimport refrom google.colab import filesimport ipywidgets as widgetsfrom IPython.display import display, clear_output, HTML

uploaded = files.upload()arquivos_pdf = list(uploaded.keys())

dados = []produtos = []

def limpar(txt):return re.sub(r"\s+", " ", str(txt)).strip()

def br_numero(valor):try:return float(str(valor).replace(".", "").replace(",", "."))except:return None

def tem_qtd_valor(texto):return bool(re.search(r"\s[\d.]+\s+[\d.,]+$", texto))

def extrair_linha_mov(texto):texto = limpar(texto)

m = re.search(
    r"^(\d{2}/\d{2}/\d{4})\s+(\d{6,})\s+(.+?)\s+([\d\.]+)\s+([\d\.,]+)$",
    texto
)

if m:
    return {
        "Data": m.group(1),
        "Nº Produto": m.group(2),
        "Tipo de Movimentação": limpar(m.group(3)),
        "Quantidade": br_numero(m.group(4)),
        "Valor": br_numero(m.group(5))
    }

m = re.search(
    r"^(\d{2}/\d{2}/\d{4})\s+(.+?)\s+(\d{6,})\s+([\d\.]+)\s+([\d\.,]+)$",
    texto
)

if m:
    return {
        "Data": m.group(1),
        "Nº Produto": m.group(3),
        "Tipo de Movimentação": limpar(m.group(2)),
        "Quantidade": br_numero(m.group(4)),
        "Valor": br_numero(m.group(5))
    }

return None

def extrair_produto_linha(linha):linha = limpar(linha)

m = re.search(r"Produto\s+(.*?)\s+Unidade", linha)
if m:
    return limpar(m.group(1))

m = re.search(r"^(.*?)\s+Produto\s+Unidade", linha)
if m:
    return limpar(m.group(1))

return ""

total_paginas_geral = 0

for arquivo_pdf in arquivos_pdf:

produto_atual = ""
linhas_gerais = []

with pdfplumber.open(arquivo_pdf) as pdf:
    total_paginas_geral += len(pdf.pages)

    for num_pagina, page in enumerate(pdf.pages, start=1):

        texto = page.extract_text(
            x_tolerance=1,
            y_tolerance=1,
            layout=False
        )

        if not texto:
            continue

        for linha in texto.split("\n"):
            linha = limpar(linha)
            if linha:
                linhas_gerais.append({
                    "Página": num_pagina,
                    "Linha": linha
                })

i = 0

while i < len(linhas_gerais):

    linha = linhas_gerais[i]["Linha"]
    pagina = linhas_gerais[i]["Página"]

    if "Unidade" in linha and "Estoque" in linha and "Valor" in linha:

        bloco_produto = linha
        j = i - 1

        while j >= 0:

            anterior = linhas_gerais[j]["Linha"]

            if re.match(r"^\d{2}/\d{2}/\d{4}", anterior):
                break
            if anterior.startswith("Total"):
                break
            if anterior.startswith("Data"):
                break
            if "Unidade" in anterior and "Estoque" in anterior:
                break
            if "N° Tipo de Movimentação" in anterior:
                break
            if "Nº Tipo de Movimentação" in anterior:
                break
            if "Entradas e Saídas" in anterior:
                break
            if "PREFEITURA" in anterior:
                break
            if "SECRETARIA" in anterior:
                break
            if "Página" in anterior:
                break

            bloco_produto = anterior + " " + bloco_produto
            j -= 1

        produto = extrair_produto_linha(bloco_produto)

        if produto:
            produto_atual = produto

            produtos.append({
                "Página": pagina,
                "Produto": produto_atual
            })

    if re.match(r"^\d{2}/\d{2}/\d{4}", linha):

        movimento = linha
        j = i + 1

        while j < len(linhas_gerais):

            proxima = linhas_gerais[j]["Linha"]

            if re.match(r"^\d{2}/\d{2}/\d{4}", proxima):
                break
            if "Unidade" in proxima and "Estoque" in proxima and "Valor" in proxima:
                break
            if proxima.startswith("Produto"):
                break
            if proxima.startswith("Total"):
                break
            if "N° Tipo de Movimentação" in proxima:
                break
            if "Nº Tipo de Movimentação" in proxima:
                break

            movimento += " " + proxima

            if tem_qtd_valor(movimento):
                break

            j += 1

        mov = extrair_linha_mov(movimento)

        if mov and produto_atual:
            dados.append({
                "Página": pagina,
                "Data": mov["Data"],
                "Nº Produto": mov["Nº Produto"],
                "Tipo de Movimentação": mov["Tipo de Movimentação"],
                "Produto": produto_atual,
                "Quantidade": mov["Quantidade"],
                "Valor": mov["Valor"]
            })

        i = j

    i += 1

df = pd.DataFrame(dados)df_produtos = pd.DataFrame(produtos).drop_duplicates()

if df.empty:print("Nenhuma movimentação foi extraída.")else:df["Data"] = pd.to_datetime(df["Data"], format="%d/%m/%Y", errors="coerce")df_filtrado = df.copy()

def mostrar_cards(base):
    total_lancamentos = len(base)
    total_produtos_distintos = base["Produto"].nunique()
    valor_total = base["Valor"].sum()

    html = f"""
    <div style="display:flex; gap:15px; margin:15px 0;">
        <div style="padding:15px; background:#f2f2f2; border-radius:10px; width:220px;">
            <h4>Total de Lançamentos</h4>
            <h2>{total_lancamentos:,.0f}</h2>
        </div>

        <div style="padding:15px; background:#f2f2f2; border-radius:10px; width:220px;">
            <h4>Produtos Distintos</h4>
            <h2>{total_produtos_distintos:,.0f}</h2>
        </div>

        <div style="padding:15px; background:#f2f2f2; border-radius:10px; width:220px;">
            <h4>Valor Total</h4>
            <h2>R$ {valor_total:,.2f}</h2>
        </div>
    </div>
    """

    display(HTML(html))

filtro_produto = widgets.Text(
    description="Produto:",
    placeholder="Digite o nome do produto",
    layout=widgets.Layout(width="700px")
)

filtro_data = widgets.DatePicker(
    description="Dia/Mês/Ano:"
)

botao_consultar = widgets.Button(
    description="Consultar",
    button_style="info"
)

botao_limpar = widgets.Button(
    description="Limpar Filtros",
    button_style="warning"
)

botao_baixar = widgets.Button(
    description="Baixar Excel",
    button_style="success"
)

saida = widgets.Output()

def consultar(b):
    global df_filtrado

    with saida:
        clear_output()

        df_filtrado = df.copy()

        if filtro_produto.value.strip():
            df_filtrado = df_filtrado[
                df_filtrado["Produto"].str.contains(
                    filtro_produto.value.strip(),
                    case=False,
                    na=False
                )
            ]

        if filtro_data.value:
            data_escolhida = pd.to_datetime(filtro_data.value)
            df_filtrado = df_filtrado[df_filtrado["Data"] == data_escolhida]

        mostrar_cards(df_filtrado)

        print(f"Registros encontrados: {len(df_filtrado)}")
        display(df_filtrado.head(200).reset_index(drop=True))

def limpar_filtros(b):
    global df_filtrado

    filtro_produto.value = ""
    filtro_data.value = None
    df_filtrado = df.copy()

    with saida:
        clear_output()
        mostrar_cards(df_filtrado)
        print("Filtros limpos.")
        display(df_filtrado.head(200).reset_index(drop=True))

def baixar_excel(b):
    arquivo_saida = "relatorio_extraido.xlsx"

    resumo = (
        df_filtrado.groupby("Produto")
        .agg(
            Total_Lancamentos=("Produto", "count"),
            Valor_Total=("Valor", "sum")
        )
        .reset_index()
    )

    with pd.ExcelWriter(arquivo_saida, engine="openpyxl") as writer:
        df_filtrado.to_excel(writer, sheet_name="Movimentacoes", index=False)
        resumo.to_excel(writer, sheet_name="Resumo", index=False)
        df_produtos.to_excel(writer, sheet_name="Produtos PDF", index=False)

    files.download(arquivo_saida)

botao_consultar.on_click(consultar)
botao_limpar.on_click(limpar_filtros)
botao_baixar.on_click(baixar_excel)

print("Processamento concluído.")
print(f"PDFs carregados: {len(arquivos_pdf)}")
print(f"Total de páginas: {total_paginas_geral}")
print(f"Total de produtos encontrados no PDF: {df_produtos['Produto'].nunique()}")
print(f"Total de movimentações extraídas: {len(df)}")

mostrar_cards(df)

display(filtro_produto)
display(filtro_data)

display(widgets.HBox([
    botao_consultar,
    botao_limpar,
    botao_baixar
]))

display(saida)
