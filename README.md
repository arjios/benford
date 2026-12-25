Como o Sistema Funciona:

    Interface Intuitiva: O sistema apresenta uma interface limpa e moderna com explicação sobre a Lei de Benford.

    Fontes de Dados:

        População de países (via API REST Countries)

        Preços de ações (dados simulados)

        Magnitudes de terremotos (dados simulados)

        Dados personalizados (gerados para seguir a Lei de Benford)

    Funcionalidades:

        Busca dados de APIs públicas

        Extrai o primeiro dígito significativo de cada número

        Compara a distribuição observada com a distribuição esperada pela Lei de Benford

        Exibe gráficos comparativos

        Calcula métricas de conformidade

    Referenncias:

        População municipios brasileiros: https://www.ibge.gov.br/estatisticas/sociais/populacao/9103-estimativas-de-populacao.html

        Conversão .CSV para .JSON: https://www.convertcsv.com/csv-to-json.htm
        
        ```mermaid
        flowchart TD
    A([Início]) --> B[Usuário seleciona fonte de dados]
    B --> C{Tipo de Fonte}
    C -->|API| D[Busca população na REST Countries]
    C -->|Simulado| E[Gera preços de ações / terremotos]
    C -->|Personalizado| F[Gera ou carrega dados customizados]
    
    D & E & F --> G[Extrai o 1º dígito significativo 1 a 9]
    G --> H[Calcula frequência observada %]
    H --> I[Compara com distribuição esperada de Benford]
    I --> J[Calcula métricas de conformidade]
    J --> K[Renderiza gráficos comparativos na UI]
    K --> L([Fim])
    ```
        
        
