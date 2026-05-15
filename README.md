🚀 API Testing - Serverest (Postman)
Este repositório contém uma suíte de testes automatizados para a API ServeRest, desenvolvida utilizando o Postman. O objetivo é validar fluxos principais de usuários e produtos, garantindo a integridade dos endpoints e regras de negócio.

📋 Funcionalidades Testadas
Autenticação: Validação de login com sucesso e tratamento de erros.

Usuários: Testes de criação, listagem e exclusão de usuários.

Produtos: Validação de CRUD de produtos, incluindo verificações de token de autorização.

Testes de Contrato: Validação de status codes e estruturas de resposta (JSON).

🛠️ Tecnologias Utilizadas
Postman - Ferramenta de desenvolvimento de API.

ServeRest - API pública utilizada para estudos de teste.

JavaScript - Scripts de pré-requisição e testes (Postman Sandbox).

📁 Estrutura do Projeto
Serverest-teste-api.postman_collection.json: Contém todas as requisições e scripts de teste.

Severest.postman_environment.json: Contém as variáveis de ambiente (URL base, tokens, etc.).

🚀 Como Executar os Testes
1. Pré-requisitos
Ter o Postman instalado (Desktop ou Web).

Ou ter o Newman instalado globalmente (npm install -g newman) para rodar via terminal.

2. Importando para o Postman
Faça o download dos arquivos .json deste repositório.

No Postman, clique em Import.

Arraste os arquivos da Collection e do Environment.

No canto superior direito, selecione o environment Severest.

3. Executando
Pelo Postman: Selecione a Collection e clique em Run collection.

Pelo Terminal (Newman):

Bash
newman run Serverest-teste-api.postman_collection.json -e Severest.postman_environment.json
📝 Exemplos de Testes Aplicados
Como visto na imagem do projeto, utilizamos validações automáticas como:

JavaScript
pm.test("Status code is 200", () => {
    pm.response.to.have.status(200);
});

pm.test("Validar mensagem de sucesso", () => {
    const jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Login realizado com sucesso");
});


---

# 🚀 Gerar relatório no GitHub Actions

Você também pode automatizar isso no CI/CD.

Exemplo:

```yaml id="0dgfbd"
- name: Executar testes
  run: |
    newman run Serverest-teste-api.postman_collection.json \
    -e Severest.postman_environment.json \
    -r cli,htmlextra \
    --reporter-htmlextra-export reports/report.html

✨ Projeto desenvolvido para fins de estudo em QA Automation.