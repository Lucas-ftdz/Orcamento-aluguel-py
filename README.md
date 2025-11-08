# Orcamento-aluguel-py
Objetivo do Programa O sistema tem como objetivo gerar um orçamento de aluguel baseado nas escolhas do cliente: tipo de imóvel, quantidade de quartos, vagas na garagem e se possui crianças (caso selecione apartamento). Após o cálculo, o sistema gera um arquivo CSV contendo as 12 parcelas mensais do aluguel + parcelas do contrato.
Requisitos implementados

Tipos de locação: Apartamento (R$700/1 quarto), Casa (R$900/1 quarto), Estudio (R$1200).
Adicionais:
Apartamento 2 quartos: +R$200.
Casa 2 quartos: +R$250.
Vaga de garagem (apartamento/casa): R$300 por vaga.
Estúdio: 2 vagas = R$250; vagas adicionais = R$60 cada.
Desconto:
Apartamentos têm 5% de desconto se não houver crianças.
Contrato imobiliário: R$2.000 dividido em até 5 vezes.
Geração de CSV com 12 parcelas mensais (aluguel + parcela do contrato quando aplicável).
Estrutura do projeto

models.py - classes e lógica de cálculo (POO).
utils.py - funções utilitárias e formatação.
main.py - exemplo de execução que gera sample_orcamento.csv.
flowchart.mmd - fluxograma em Mermaid (pode ser convertido em imagem em ferramentas que suportam Mermaid).
video_pitch.txt - roteiro curto para o pitch de até 4 minutos.
Como usar

Copie os arquivos para uma pasta.
Execute python main.py (recomendado em ambiente com Python 3.8+).
O programa gera sample_orcamento.csv.
Como rodar a interface Web (Flask)

Instale as dependências:
pip install flask
Execute:
python app.py
Acesse no navegador: http://127.0.0.1:5000
Itens gerados automaticamente

✅ CSV com 12 parcelas
✅ Fluxograma (PDF + Mermaid)
✅ API web Flask para gerar orçamento interativo
✅ POO aplicada com regras do negócio
