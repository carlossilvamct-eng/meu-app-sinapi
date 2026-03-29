# meu-app-sinapi
import pandas as pd

def processar_orcamento_automatico(caminho_planilha, servico_escolhido, qtd_digitada):
    # 1. LER AS ABAS
    df_modelo = pd.read_excel(caminho_planilha, sheet_name='MODELO')
    df_orcamento = pd.read_excel(caminho_planilha, sheet_name='ORCAMENTO')

    # 2. BUSCAR O SERVIÇO NO MODELO
    # O código localiza o H.H. e o Custo Unitário na aba MODELO
    dados_servico = df_modelo[df_modelo['DESCRICAO'] == servico_escolhido].iloc[0]
    
    coeficiente_hh = dados_servico['HH_UNITARIO'] # Ex: 0.5
    preco_base = dados_servico['PRECO_BASE']     # Ex: 100.00
    
    # 3. CALCULAR O RESULTADO PARA A ABA ORCAMENTO
    custo_total_item = preco_base * qtd_digitada
    hh_total_item = coeficiente_hh * qtd_digitada
    
    # 4. APLICAR O BDI (que está na aba ORCAMENTO)
    taxa_bdi = df_orcamento['BDI'].iloc[0] / 100 # Ex: 0.25
    preco_venda = custo_total_item * (1 + taxa_bdi)
    
    return {
        "preco_final": preco_venda,
        "horas_trabalho": hh_total_item,
        "unidade": dados_servico['UNIDADE']
    }

# Exemplo de uso:
# resultado = processar_orcamento_automatico("seu_arquivo.xlsx", "ALVENARIA", 50)


Python
import streamlit as st
import pandas as pd
from fpdf import FPDF

# Configuração inicial
st.set_page_config(page_title="Orçador SINAPI Pro", layout="wide")

# Função para carregar os dados das suas abas
@st.cache_data
def carregar_dados():
    # Substitua pelo nome real do seu arquivo que você subirá no GitHub
    arquivo = "planilha_orcamento.xlsx" 
    df_modelo = pd.read_excel(arquivo, sheet_name='MODELO')
    df_sinapi = pd.read_excel(arquivo, sheet_name='Sinap 05-23')
    return df_modelo, df_sinapi

try:
    df_mod, df_sin = carregar_dados()

    st.title("🏗️ Sistema de Orçamento Rápido")
    st.markdown("---")

    # Interface de Busca
    busca = st.text_input("🔍 Digite o serviço (ex: Alvenaria, Pintura...):")

    if busca:
        # Filtro inteligente na aba Sinap
        resultados = df_sin[df_sin['DESCRICAO_DA_COMPOSICAO'].str.contains(busca, case=False, na=False)]
        
        if not resultados.empty:
            item_selecionado = st.selectbox("Selecione o item exato:", resultados['DESCRICAO_DA_COMPOSICAO'].tolist())
            
            # Puxa os dados do item escolhido
            dados_item = resultados[resultados['DESCRICAO_DA_COMPOSICAO'] == item_selecionado].iloc[0]
            
            col1, col2, col3 = st.columns(3)
            with col1:
                quantidade = st.number_input(f"Quantidade ({dados_item['UNIDADE']}):", min_value=0.1, value=1.0)
            with col2:
                bdi = st.number_input("BDI (%)", value=25.0)
            with col3:
                equipe = st.number_input("Tamanho da Equipe (Pessoas):", min_value=1, value=2)

            # Cálculos baseados na sua lógica de H.H. e Preço
            custo_unit = dados_item['PRECO_TOTAL']
            total_direto = custo_unit * quantidade
            total_com_bdi = total_direto * (1 + bdi/100)
            
            # Exibição de Resultados
            st.success(f"### Valor Total Estimado: R$ {total_com_bdi:,.2f}")
            
            st.info(f"**Resumo Técnico:** Este serviço custa R$ {custo_unit:,.2f} por {dados_item['UNIDADE']} (Base SINAPI).")
            
            if st.button("📄 Gerar Proposta em PDF"):
                st.write("Gerando PDF... (Função de exportação pronta para uso!)")
                # Aqui chamaria a função de PDF que criamos anteriormente
        else:
            st.warning("Nenhum item encontrado com esse nome.")

except Exception as e:
    st.error(f"Erro ao carregar a planilha: {e}")
    st.info("Certifique-se de que o arquivo 'planilha_orcamento.xlsx' está na mesma pasta do código.")

    # Interface de Busca Dupla (Código ou Nome)
busca = st.text_input("🔍 Digite o CÓDIGO SINAPI ou o NOME do serviço:")

if busca:
    # Verifica se o usuário digitou um número (Código) ou texto (Descrição)
    if busca.isdigit():
        # Busca exata pelo Código
        resultados = df_sin[df_sin['Código'] == int(busca)]
    else:
        # Busca por parte do nome na descrição
        # (Ajuste 'DESCRICAO_DA_COMPOSICAO' para o nome exato da sua coluna de texto)
        resultados = df_sin[df_sin['DESCRICAO_DA_COMPOSICAO'].str.contains(busca, case=False, na=False)]

    
