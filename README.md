# 🗺️ Mapa das Regionais de BH no Power BI (via R)

Este guia ensina como criar um mapa dinâmico de Belo Horizonte buscando as fronteiras geográficas diretamente da **API de Dados Abertos da PBH**. Ao importar o mapa dentro do script R, garantimos que os polígonos fiquem perfeitos e detalhados.

## 📋 Pré-requisitos

1.  **R instalado** e configurado no Power BI (*Arquivo > Opções > Script do R*).
2.  **Pacotes necessários:** Abra seu R ou RStudio e instale estes cinco pacotes:
    ```R
    install.packages(c("sf", "ggplot2", "dplyr", "jsonlite", "httr"))
    ```

---

## 🛠️ Passo 1: Configurando o Visual no Power BI

1.  Clique no ícone **Visual de Script R** no painel de Visualizações.
2.  Arraste para o campo **Valores** (nesta ordem exata para facilitar):
    *   A coluna com o **Nome da Regional** (ex: "Centro-Sul", "Barreiro").
    *   A coluna com o **Valor Numérico** que você quer colorir (ex: "Total de Vendas", "População").

---

## 💻 Passo 2: O Código R (Copie e Cole)

No Editor de Script R que abriu no Power BI, apague tudo e cole o código abaixo:

```R
# 1. CARREGAR BIBLIOTECAS
library(sf)
library(ggplot2)
library(dplyr)
library(jsonlite)
library(httr)

# Desativar geometria esférica (evita erros em mapas de cidades)
sf_use_s2(FALSE)

# --- ETAPA 1: BUSCAR O MAPA DA API (COM DISFARCE DE NAVEGADOR) ---
url_api <- "https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=5a2a445f-78b1-4d66-bf8c-06af3d2bffcd&limit=100"

# Simulamos um navegador para evitar o erro '403 Forbidden'
resposta <- GET(url_api, add_headers("User-Agent" = "Mozilla/5.0"))
conteudo <- content(resposta, as = "text", encoding = "UTF-8")
dados_bh <- fromJSON(conteudo)

# Converte o texto da API em um mapa real (Objeto SF)
mapa_sf <- st_as_sf(dados_bh$result$records, wkt = "GEOMETRIA", crs = 4326)

# --- ETAPA 2: CRUZAR COM SEUS DADOS DO POWER BI ---
# O Power BI entrega os dados no dataframe chamado 'dataset'
col_nome_pbi <- colnames(dataset)[1] # Primeira coluna arrastada
col_valor_pbi <- colnames(dataset)[2] # Segunda coluna arrastada

# Padronizar nomes para garantir que o 'Join' funcione (Tudo em Maiúsculo)
mapa_sf$NOME_DISTRITO_SANITARIO <- trimws(toupper(mapa_sf$NOME_DISTRITO_SANITARIO))
dataset[[col_nome_pbi]] <- trimws(toupper(as.character(dataset[[col_nome_pbi]])))

# Une o mapa com seus dados
mapa_final <- left_join(mapa_sf, dataset, by = c("NOME_DISTRITO_SANITARIO" = col_nome_pbi))

# --- ETAPA 3: RENDERIZAR O MAPA ---
mapa_final$rotulo <- paste0(mapa_final$NOME_DISTRITO_SANITARIO, "\n", mapa_final[[col_valor_pbi]])

ggplot(data = mapa_final) +
  geom_sf(aes(fill = .data[[col_valor_pbi]]), color = "white", size = 0.5) +
  geom_sf_text(aes(label = rotulo), color = "white", size = 3, fontface = "bold") +
  scale_fill_gradient(low = "#82c3ff", high = "#003b80", na.value = "#d3d3d3") +
  theme_void() +
  theme(
    legend.position = "none",
    plot.background = element_rect(fill = "transparent", color = NA)
  )
```

---

## 🎨 Como Personalizar seu Mapa

Você pode alterar o visual modificando pequenas partes do código acima:

### 1. Alterar as Cores
No comando `scale_fill_gradient`, mude as cores hexadecimais:
*   `low = "#FF0000"` (Cor para valores baixos - ex: Vermelho).
*   `high = "#00FF00"` (Cor para valores altos - ex: Verde).
*   `na.value = "grey"` (Cor para regionais que não têm dados no seu filtro).

### 2. Ajustar o Texto (Rótulos)
No comando `geom_sf_text`:
*   `size = 4`: Aumenta ou diminui o tamanho da letra.
*   `color = "black"`: Muda a cor do texto para preto (melhor se o fundo for claro).

### 3. Remover ou Mostrar a Legenda
No `theme()`, troque `legend.position = "none"` por:
*   `legend.position = "right"` (Para mostrar a escala de cores ao lado).