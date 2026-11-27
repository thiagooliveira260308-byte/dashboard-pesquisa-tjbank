📊 Dashboard – Pesquisa de Satisfação de Viagens Corporativas (TJBANK)

Dashboard interativo, feito em HTML, CSS e JavaScript, que analisa os resultados de uma pesquisa de satisfação sobre o serviço de viagens corporativas do TJBANK.

⚠️ Projeto de demonstração. O TJBANK é um banco fictício e todos os dados (nomes, e-mails, respostas e comentários) foram criados para fins de portfólio. Nenhuma informação real é utilizada.

🔗 Demo online: https://thiagooliveira260308-byte.github.io/dashboard-pesquisa-tjbank/ 📝 Formulário da pesquisa: https://docs.google.com/forms/d/e/1FAIpQLSe_KALpUkhNlxnhU3qv-z5_3f-xUYer7cjyhj1LN1PSkL5_fQ/viewform

Como usar
Abra a demo (ou o arquivo index.html no navegador).
Clique no botão de upload e selecione a planilha data/Base-Respostas-Pesquisa-TJBANK.xlsx.
O dashboard calcula tudo na hora, direto no navegador. Nada é enviado a servidor.

A planilha precisa ter as abas Base, Respostas e Pendentes.

O que o dashboard mostra
Total de pessoas na base, respondentes, pendentes e % de adesão
Notas por pergunta (Excelente, Bom, Regular, Insatisfeito, Não se Aplica)
Análise dos comentários e sugestões de melhoria
Lista de colaboradores que ainda não responderam
Como a pesquisa foi montada
Formulário criado no Google Forms com 6 perguntas de satisfação em escala e 1 campo aberto de comentários
Respostas fictícias geradas e enviadas por script (Google Apps Script)
Respostas exportadas para planilha e lidas pelo dashboard
Tecnologias

HTML · CSS · JavaScript · Chart.js · SheetJS (leitura de .xlsx) · Google Forms / Apps Script

Estrutura
index.html
data/
  Base-Respostas-Pesquisa-TJBANK.xlsx
README.md
