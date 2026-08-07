# 📊 People & Operations 360° | Dashboard Integrado em Power BI

O **People & Operations 360°** é uma solução completa de Business Intelligence desenvolvida no Power BI para fornecer visibilidade estratégica e operacional sobre a força de trabalho, alocação de projetos, distribuição salarial e estrutura organizacional de uma corporação.

O projeto foi construído a partir do banco de dados relacional clássico de gestão empresarial (**Company DB**), englobando modelagem de dados multidimensional, resolução de ambiguidades relacionais, medidas em DAX avançado e design de dashboards focados em UX/UI executivo.

---

## 🖥️ Estrutura do Dashboard

O relatório é dividido em **3 páginas interativas e complementares**:

### 1. Visão Geral de RH & Folha Pagamento

<img width="1501" height="829" alt="image" src="https://github.com/user-attachments/assets/2e293914-74c3-4e1d-9d86-2df6bf468d22" />

* **Foco:** Análise quantitativa e financeira do capital humano.
* **KPIs Executivos:** Headcount total, valor total da folha salarial e média salarial corporativa.
* **Visuais:**
* Distribuição salarial agrupada por departamento.
* Segmentação por faixas salariais e gênero.
* Tabela de detalhamento individual de colaboradores.



---

### 2. Gestão de Projetos & Alocação de Horas

<img width="1501" height="830" alt="image" src="https://github.com/user-attachments/assets/e17d4f0b-bf3e-44a3-a8d8-9d40bb18a5d0" />

* **Foco:** Produtividade, esforço e utilização de recursos por projeto e unidade geográfica.
* **KPIs Executivos:**
* **Total de Projetos Ativos:** 6
* **Total de Horas Alocadas:** 275,00 hrs
* **Média de Horas por Alocação:** 17,19 hrs
* **Colaboradores Alocados:** 8


* **Visuais:**
* **Horas Trabalhadas por Projeto:** Gráfico de barras horizontais categorizado por projeto.
* **Distribuição Geográfica:** Gráfico de rosca com alocação por localização (*Stafford, Houston, Bellaire, Sugarland*).
* **Esforço por Departamento:** Gráfico de colunas empilhadas correlacionando projetos e departamentos.
* **Matriz de Alocação:** Tabela detalhada de horas por colaborador, projeto e local de execução.



---

### 3. Estrutura Organizacional & Governança

<img width="1498" height="832" alt="image" src="https://github.com/user-attachments/assets/04fb5842-47de-4290-b832-7c40c02e903c" />

* **Foco:** Mapeamento de liderança, hierarquia corporativa e gestão de dependentes.
* **KPIs Executivos:**
* **Total de Departamentos:** 3
* **Total de Gerentes:** 3
* **Total de Dependentes:** 7
* **Média de Dependentes / Funcionário:** 0,88


* **Visuais:**
* **Organograma Dinâmico (Árvore de Decomposição):** Navegação hierárquica interativa detalhando o desdobramento da equipe a partir de cada Supervisor (`Nome_Supervisor` ➔ `Name`).
* **Distribuição de Dependentes:** Gráfico de rosca detalhando o grau de parentesco (*Spouse, Daughter, Son*).
* **Quadro de Gestão de Departamentos:** Tabela de governança exibindo departamento, nome do gerente responsável, data de início da gestão e localizações físicas agregadas.



---

## 🛠️ Modelagem de Dados & Arquitetura

A modelagem de dados foi estruturada a partir de tabelas relacionais do banco `Company`:

* `employee` (Dados cadastrais e salariais dos funcionários)
* `departament` (Departamentos e gerência)
* `dept_locations` (Localizações físicas dos departamentos)
* `project` (Projetos mantidos pela empresa)
* `works_on` (Tabela fato/ponte de horas alocadas por projeto)
* `dependent` (Dependentes cadastrados)

### 🚀 Desafios Técnicos Resolvidos

1. **Eliminação de Ambiguidade e Loops de Relacionamento (Circular Dependency):**
* Ajuste nas direções de filtro cruzado (*Single Cross-Filter Direction*) para evitar conflitos de propagação de filtros entre `departament`, `employee`, `works_on` e `project`.
* Desativação do caminho redundante `departament` ➔ `project` e ativação do relacionamento primário `employee` ➔ `works_on` via `Ssn = Essn`.


2. **Agregação de Múltiplas Localizações sem Duplicação de Linhas:**
* Utilização da função `CONCATENATEX` para agrupar as unidades operacionais de um departamento em um único campo de texto, preservando a granularidade da tabela visual.


3. **Mapeamento Dinâmico de Liderança e Supervisores em DAX:**
* Uso da função `LOOKUPVALUE` associada a `SELECTEDVALUE` para recuperar dinamicamente o nome do gerente e dos supervisores diretamente a partir de suas chaves primárias/estrangeiras (`Mgr_ssn` e `Super_ssn`).



---

## 📐 Medidas e Fórmulas DAX Destacadas

### 1. Concatenar Localizações do Departamento

```dax
Localizacoes_Depto = 
CONCATENATEX(
    dept_locations, 
    dept_locations[Dlocation], 
    ", "
)

```

### 2. Mapeamento de Nome do Gerente por Departamento

```dax
Nome_Gerente = 
LOOKUPVALUE(
    employee[Name],
    employee[Ssn],
    SELECTEDVALUE(departament[Mgr_ssn])
)

```

### 3. Mapeamento do Supervisor

```dax
Nome_Supervisor = 
LOOKUPVALUE(
    employee[Name],
    employee[Ssn],
    employee[Super_ssn]
)

```

### 4. Média de Dependentes por Colaborador

```dax
Media_Dependentes = 
DIVIDE(
    COUNT(dependent[Dependent_name]), 
    COUNT(employee[Ssn])
)

```

---

## 🎨 Boas Práticas e UX Design Aplicados

* **Hierarquia Visual Consistente:** Distribuição em grade (*Grid Design*) com cartões KPI alinhados no topo e gráficos organizados por relevância de leitura.
* **Paleta de Cores Coesa:** Uso de tons azuis, laranjas e neutros desaturados para garantir contraste e acessibilidade.
* **Interatividade & Drill-Through:** Filtros laterais (*Slicers*) sincronizados e integração com o visual **Árvore de Decomposição** para navegação *drill-down* intuitiva.
* **Formatação Rigorosa de Dados:** Formatação padronizada para datas (`dd/MM/yyyy`), moedas e números decimais.

---

## 📂 Como Executar ou Visualizar o Projeto

1. Faça o clone ou download deste repositório.
2. Abra o arquivo `.pbix` no **Power BI Desktop**.
3. Certifique-se de atualizar as fontes de dados caso conecte a um banco de dados SQL local/remoto.

---

*Desenvolvido por **Vítor Cavalcante Souza**.*
