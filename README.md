<div align="center">

# 🚀 Pipeline de Dados Serverless na AWS

### Do arquivo CSV à consulta SQL

![Amazon S3](https://img.shields.io/badge/Amazon_S3-armazenamento-2E8B57?style=for-the-badge)
![AWS Glue](https://img.shields.io/badge/AWS_Glue-ETL_e_catálogo-7C3AED?style=for-the-badge)
![Amazon Athena](https://img.shields.io/badge/Amazon_Athena-SQL-2563EB?style=for-the-badge)
![AWS IAM](https://img.shields.io/badge/AWS_IAM-acesso-DC2626?style=for-the-badge)

</div>

---

## 🎯 Objetivo

> [!IMPORTANT]
> **Transformar um arquivo CSV em uma tabela consultável por SQL**, preservando o dado original e sem administrar servidores.

| ❌ Antes | ✅ Depois |
|---|---|
| Arquivo CSV isolado | Tabela catalogada e consultável |
| Sem schema registrado | Colunas e tipos no Data Catalog |
| Tratamento feito à mão | Transformação reproduzível em um job |



---

## 🗺️ Arquitetura

<p align="center">
  <img src="docs/arquitetura.svg" alt="Diagrama da arquitetura: CSV, Amazon S3, AWS Glue, Data Catalog e Amazon Athena, com AWS IAM controlando o acesso" width="100%">
</p>


**Legenda:** 🟨 origem · 🟩 armazenamento · 🟪 processamento · 🩷 catálogo · 🟦 consulta · 🟥 segurança

---

## 🛠️ O que foi feito

| Etapa | O que fiz | Resultado |
|:--|:--|:--|
| **① Ingestão** | Carreguei o CSV no S3, em `raw/` | Original preservado para reprocessamento |
| **② Transformação** | Criei um Glue Job que trata os dados e grava em Parquet | Dados prontos para análise em `processed/` |
| **③ Catalogação** | Executei um Crawler sobre os dados tratados | Tabela registrada no Data Catalog |
| **④ Consumo** | Consultei a tabela no Athena | Análises em SQL direto sobre o S3 |
| **🔐 Acesso** | Configurei a role e as políticas no IAM | Cada serviço acessa só o necessário |


<!--

### 🧹 Transformações aplicadas

[PREENCHER: exemplos são padronização de colunas, conversão de tipos, tratamento de nulos e remoção de duplicados]

---

<!--       ------   Colocar print de query real 

## 📊 Resultado

```sql
SELECT *
FROM nome_do_database.nome_da_tabela
LIMIT 10;
```

[PREENCHER: uma pergunta que os dados respondem e a resposta obtida]

     ------    Colocar print de resultado do Athena e Respostas Insighths que gerei através delasl 
-->
<!-- Depois de salvar o print, remova os marcadores de comentário:
![Consulta no Athena](docs/athena.png)

---
-->




<!--         ---  Colocar decisões reais do vídeo ou que eu tomei
## 💡 Decisões técnicas

| Decisão | Motivo |
|---|---|
| **Parquet** | Formato colunar e comprimido, que reduz a leitura e o custo no Athena |
| **Camadas `raw` e `processed`** | Separam o dado de origem do dado pronto para consumo |
| **Serverless** | Não há cluster para administrar |
| **Menor privilégio** | Limita o que cada role pode acessar |

---

## 📁 Estrutura do repositório    --  Atualizar com estrutura real

```
.
├── README.md
├── 📂 data/sample.csv          # amostra pública ou fictícia
├── 📂 src/glue_job.py          # script do job
├── 📂 sql/consultas.sql        # consultas no Athena
├── 📂 iam/glue-policy.json     # política sem IDs de conta
└── 📂 docs/                    # evidências de execução
```

---
-->


## ▶️ Como reproduzir

<details>
<summary><b>Clique para ver o passo a passo</b></summary>

<br>

1. Crie um bucket com os prefixos `raw/`, `processed/` e `athena-results/`.
2. Crie a role do Glue com leitura em `raw/`, leitura e escrita em `processed/`, acesso ao Data Catalog e logs no CloudWatch.
3. Envie o CSV para `raw/`.
4. Crie o Glue Job com `src/glue_job.py`, ajuste os caminhos e execute.
5. Crie o database e um crawler apontando para `processed/`. Execute o crawler.
6. No Athena, defina `athena-results/` como local dos resultados e rode as consultas.

</details>

> [!WARNING]
> Glue, Athena e S3 podem gerar cobrança. Remova os recursos ao terminar os testes.

---

## 🔭 Próximos passos

- [ ] Particionar os dados tratados
- [ ] Validar a qualidade dos dados
- [ ] Orquestrar com Step Functions ou Glue Workflows
- [ ] Monitorar falhas com CloudWatch
- [ ] Provisionar a infraestrutura com Terraform

---

## 📚 Referências

Projeto de estudo baseado em: Tutorial Pipeline de ETL com AWS Glue + Amazon S3 + Athena, 
Alexandre Polselli | Data Universe
[link do vídeo](https://www.youtube.com/watch?v=Q98SSd1rCCQ&t=1128s)

## 👤 Autor

**Juliano Neres** · Profissional de Dados/produtos e estudante de Análise e Desenvolvimento de Sistemas na FATEC

🔗 LinkedIn: https://www.linkedin.com/in/julianoneres/
