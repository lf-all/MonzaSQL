# Monza SQL

Um cliente SQL moderno com visual inspirado na estética **Frutiger Aero** (*Vista Aero Dark Glass*), focado em praticidade, segurança e velocidade para gerenciar bancos de dados locais e remotos diretamente do seu computador.

## 💻 Como Usar (Releases e Executável Portable)

O **Monza SQL** é distribuído como um aplicativo desktop pronto para uso, sem necessidade de configurar servidores ou ambientes de desenvolvimento.

1. **Baixe a Release:** Acesse a aba **Releases** aqui no GitHub e baixe o arquivo correspondente ao seu sistema operacional:

   * **Windows:** Executável **Portable** (`.exe` — basta baixar e abrir, sem necessidade de instalação).

   * **Linux:** Pacote `.AppImage` ou `.deb`.

   * **macOS:** Imagem `.dmg` ou `.zip`.

2. **Abra o Aplicativo:**

   * *Nota para Windows/macOS:* Como o executável ainda não possui assinatura digital comercial, o sistema operacional pode exibir um aviso de "Editor desconhecido" (Windows SmartScreen ou Gatekeeper no macOS). Basta clicar em **"Mais informações" → "Executar assim mesmo"** para abrir o aplicativo.

3. **Conecte-se aos seus dados:**

   * **Arquivos SQLite locais:** Basta abrir ou arrastar seu arquivo `.db` / `.sqlite` para o aplicativo. Ele é lido diretamente do seu disco.

   * **Bancos Remotos (PostgreSQL, MySQL, etc.):** Clique no painel **Conexões**, insira as credenciais do seu servidor e salve. Suas senhas são criptografadas automaticamente usando o cofre nativo do seu sistema operacional (Windows DPAPI, macOS Keychain ou Linux libsecret).

## ✨ Funcionalidades e Suporte a Bancos

A interface se adapta automaticamente ao banco de dados conectado, desabilitando ações não suportadas para evitar erros de sintaxe ou geração de SQL inválido.

### Recursos Gerais

* **SQLite Local Seguro:** Leitura rápida diretamente do disco. Ao realizar alterações, o salvamento ocorre diretamente no arquivo (*in-place*), mas o Monza SQL cria automaticamente um backup de segurança (`seu_arquivo.db.bak-<timestamp>`) antes da primeira modificação da sessão.

* **Editor Visual de Registros (Row Form):** Edite linhas de tabelas do SQLite através de formulários intuitivos, sem precisar escrever `UPDATE` ou `INSERT` manualmente.

* **Proteção contra Escritas Acidentais:** Você pode configurar conexões como **Somente Leitura (`read`)**, **Leitura e Escrita (`readwrite`)** ou **Admin (`admin`)**. O modo somente leitura é imposto no nível do banco de dados, bloqueando alterações acidentais.

* **Segurança Local:** Todas as credenciais salvas ficam protegidas por criptografia AES-256-GCM vinculada ao cofre de senhas do seu computador. Caso o sistema não possua um cofre disponível, as senhas ficam apenas na memória enquanto o app estiver aberto.

* **Exportação e Histórico:** Exporte os resultados das suas consultas para **CSV** ou **JSON** e acesse rapidamente seus comandos favoritos e histórico de execução.

### Matriz de Compatibilidade

| Recurso | SQLite (Local) | PostgreSQL | MySQL | MariaDB | SQL Server | Oracle | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Status de Suporte** | ✅ Estável | ✅ Estável | ✅ Estável | ✅ Estável | ⚠️ Experimental | ⚠️ Experimental | 
| **Tabelas, Views, Colunas, PK, FK e Índices** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 
| **Schemas** | – | ✅ | *(database)* | *(database)* | ✅ | *(owner)* | 
| **Paginação Otimizada** | ✅ | ✅ | ✅ | ✅ | – | – | 
| **Modo Somente Leitura Real no Banco** | ✅ | ✅ | ✅ | ✅ | ⚠️ *(via filtro + rollback)* | ✅ | 
| **Avisos de DDL Transacional** | ✅ | ✅ | ⚠️ *(avisa commit implícito)* | ⚠️ *(avisa commit implícito)* | ✅ | ⚠️ *(avisa commit implícito)* | 
| **Editor Visual de Linhas (Formulário)** | ✅ | – *(usar SQL)* | – *(usar SQL)* | – *(usar SQL)* | – *(usar SQL)* | – *(usar SQL)* | 

## ⚠️ Limitações e Problemas Conhecidos

Antes de utilizar o Monza SQL em ambientes críticos ou de produção, esteja ciente das seguintes limitações atuais:

* **SQL Server e Oracle (Experimental):** O suporte para ambos foi implementado, mas **ainda não foi testado em servidores reais**. Além disso:

  * O SQL Server não possui suporte nativo a transações `READ ONLY` nesse fluxo; o app utiliza um filtro estrito de palavras-chave e desfaz transações (*rollback*) como medida de segurança.

  * O Oracle ainda não suporta conexões criptografadas (`tcps`) nem blocos PL/SQL complexos.

  * Nenhum dos dois aceita *connection strings* diretas nesta versão (use os campos individuais de host, porta, usuário e senha).

* **Executáveis sem Assinatura Digital:** Os executáveis não são assinados digitalmente, o que dispara alertas de segurança padrão do Windows e macOS na primeira execução.

* **Cofre de Senhas do Sistema:** A integração com o cofre nativo do sistema operacional (`safeStorage`) ainda não foi exaustivamente validada em todos os ambientes gráficos (especialmente em algumas distribuições Linux com GNOME Keyring).

* **Exportação de Dados:** A exportação para CSV ou JSON exporta apenas os registros da página carregada atualmente na grade de resultados, e não a tabela inteira.

* **Procedures e Triggers no MySQL/MariaDB:** Comandos que exigem troca de delimitador (`DELIMITER`) não são suportados pelo divisor de instruções do editor.

* **Reconexão em Consultas Truncadas (MySQL/MariaDB):** Se uma consulta retornar resultados gigantescos e for truncada pela interface, o aplicativo descarta a conexão atual e abre uma nova na próxima consulta para limpar o buffer de leitura.

Feito por **luiz f-all**
