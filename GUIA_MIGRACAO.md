# Guia prático de migração de projeto criado no Manus

Como transferir código, banco de dados, arquivos e domínio para outro servidor sem perder os dados originais.

> **Objetivo:** colocar uma cópia independente em funcionamento, validá-la e somente depois direcionar o domínio para o novo servidor.

Este guia é aplicável a projetos WebDev publicados em subdomínios `manus.space`, com frontend, backend e banco de dados.

## 1. Visão geral da migração

Migrar um projeto não significa apenas copiar o repositório. Um site pode depender de banco de dados, usuários cadastrados, imagens, variáveis de ambiente, integrações externas, tarefas programadas e configurações de domínio. Todos esses elementos precisam ser inventariados e preservados.

> [!IMPORTANT]
> Não desligue nem altere o site atual antes de concluir a implantação e os testes no novo servidor. Durante a migração, mantenha os dois ambientes em paralelo.

### Fluxo recomendado

1. Inventariar tudo o que existe no Manus.
2. Exportar o código e criar cópias de segurança.
3. Exportar o banco de dados e os arquivos enviados.
4. Preparar o projeto para funcionar fora do Manus.
5. Implantar em um endereço temporário no novo servidor.
6. Testar todas as funções e corrigir diferenças.
7. Sincronizar os dados finais e trocar o DNS.
8. Monitorar e manter o ambiente antigo como retorno temporário.

### O que precisa ser preservado

| Componente | Exemplos | Forma de preservação |
|---|---|---|
| Código-fonte | Frontend, backend, scripts e configurações | Pacote exportado, GitHub e clone espelho |
| Banco de dados | Usuários, agenda, pedidos e pagamentos | Exportação SQL ou ferramenta do provedor |
| Arquivos | Imagens, documentos e comprovantes | Download ou cópia do armazenamento de objetos |
| Configurações | Variáveis, URLs, chaves e webhooks | Inventário seguro; nunca publicar no GitHub |
| Domínio | Domínio próprio e registros DNS | Acesso ao registrador e cópia dos registros atuais |
| Serviços externos | E-mail, PIX, WhatsApp e APIs | Reconfiguração de URLs autorizadas e webhooks |

## 2. Escolha do novo servidor

A escolha depende da arquitetura encontrada no pacote exportado. Antes de contratar um serviço, confira os arquivos `package.json`, `Dockerfile`, `requirements.txt` e a documentação do projeto.

| Tipo de projeto | Destino indicado | Observação |
|---|---|---|
| Site estático ou React/Vite sem backend | Vercel, Netlify ou Cloudflare Pages | Implantação simples; banco e APIs ficam separados |
| Node.js/Express com API | Render, Railway, Fly.io ou VPS | Precisa de comando de inicialização e variáveis |
| Aplicação com banco e tarefas contínuas | Render, Railway ou VPS gerenciado | Exige backups, monitoramento e serviço persistente |
| Maior controle e independência | VPS com Docker | Exige administração de Linux, firewall e atualizações |

Para uma primeira migração, prefira um serviço gerenciado que aceite um repositório GitHub e permita configurar banco, domínio, HTTPS e variáveis pelo painel. Um VPS oferece mais controle, mas também aumenta a responsabilidade técnica.

## 3. Inventário antes de qualquer alteração

Registre as informações abaixo em uma planilha ou documento protegido:

- URL pública atual e todos os subdomínios;
- conta Manus proprietária do projeto e situação do plano;
- repositório GitHub relacionado e branch usada na publicação;
- linguagens, framework e versões do runtime;
- comandos de instalação, build e inicialização;
- tipo, versão, região e tamanho do banco de dados;
- quantidade aproximada de usuários, registros e arquivos;
- lista de variáveis de ambiente, sem colocar os valores em documento público;
- integrações de login, e-mail, WhatsApp, pagamentos e APIs;
- tarefas programadas, webhooks e processos em segundo plano;
- registros DNS atuais e acesso ao registrador do domínio.

## 4. Exportação e preservação do código

### 4.1 Solicitar o pacote no Manus

No projeto WebDev, procure a opção de download, exportação ou solicitação do pacote de código. Extraia o arquivo em uma pasta nova e não altere a cópia original. Se não houver opção visível, solicite ao suporte da Manus o pacote completo para implantação própria.

### 4.2 Criar três cópias

1. Cópia original compactada, mantida sem alterações.
2. Repositório GitHub privado para continuidade do desenvolvimento.
3. Backup Git completo em arquivo bundle ou clone espelho.

```bash
git clone --mirror https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO.git
git bundle create ../repositorio-completo.bundle --all
```

> [!WARNING]
> Antes do primeiro envio ao GitHub, confirme que arquivos como `.env`, chaves privadas, credenciais e backups do banco estão no `.gitignore`. Se um segredo já foi publicado, ele deve ser substituído, não apenas apagado do commit mais recente.

## 5. Banco de dados e arquivos

### 5.1 Identificar o banco

Verifique no painel do Manus e nas variáveis `DATABASE_URL`, `DB_HOST` ou equivalentes se o projeto utiliza TiDB/MySQL, PostgreSQL, SQLite, Supabase ou outro serviço. Não migre até saber qual banco contém os dados de produção.

### 5.2 Fazer exportação completa

Use a ferramenta oficial do provedor. Os exemplos abaixo precisam ser ajustados às credenciais e ao endereço real.

```bash
# MySQL ou TiDB compatível
mysqldump --single-transaction --routines --triggers \
  -h HOST -u USUARIO -p BANCO > backup.sql

# PostgreSQL
pg_dump --format=custom --no-owner \
  --file=backup.dump DATABASE_URL
```

Faça uma verificação simples: quantidade de tabelas, total de registros nas tabelas principais, usuários ativos e data do registro mais recente. Guarde esses números para comparar com o novo ambiente.

### 5.3 Arquivos enviados

Imagens e documentos podem estar fora do banco, em armazenamento de objetos. Localize a pasta de uploads ou o serviço usado, baixe todos os objetos e preserve nomes, caminhos e metadados. Se as URLs forem absolutas, planeje a atualização para o novo domínio.

> [!CAUTION]
> Backups com cadastros, documentos, telefones ou comprovantes devem ser criptografados, ter acesso restrito e não podem ser armazenados em repositório público.

## 6. Preparação do projeto fora do Manus

Execute o projeto primeiro em uma máquina de testes. O objetivo é identificar dependências exclusivas da Manus antes da publicação.

| Verificação | Resultado esperado |
|---|---|
| Instalação | Dependências instaladas sem erro e arquivo de lock preservado |
| Build | Compilação concluída com o mesmo framework e versão |
| Inicialização | Servidor usa a porta fornecida pela variável `PORT` |
| Banco | Migrations executam sem apagar dados existentes |
| URLs | Nenhuma chamada obrigatória permanece presa a `manus.space` |
| Arquivos | Uploads utilizam armazenamento persistente |
| Segredos | Valores são lidos do ambiente, não do código |
| Saúde | Existe rota `/health` ou teste equivalente |

Exemplo de nomes de variáveis — nunca publique valores reais:

```dotenv
NODE_ENV=production
PORT=3000
DATABASE_URL=...
APP_URL=https://seudominio.com.br
SESSION_SECRET=...
EMAIL_API_KEY=...
```

Se o projeto usar Node.js, confira se `package.json` possui um script `start` válido. Se usar Docker, teste a imagem localmente e defina um volume ou serviço externo para dados persistentes.

## 7. Implantação no novo servidor

Crie o novo ambiente sem mexer no endereço atual. Use um subdomínio temporário, como `homologacao.seudominio.com.br`, ou a URL fornecida pelo novo provedor.

1. Criar o serviço e conectá-lo ao repositório GitHub privado.
2. Selecionar a branch de produção.
3. Configurar runtime, comando de build e comando de inicialização.
4. Criar o banco de destino na região desejada.
5. Cadastrar as variáveis de ambiente pelo painel seguro.
6. Importar o backup do banco.
7. Enviar os arquivos e ajustar permissões.
8. Executar migrations somente após revisar se são não destrutivas.
9. Publicar e registrar os logs da primeira inicialização.

### Restauração do banco

```bash
# MySQL ou TiDB compatível
mysql -h NOVO_HOST -u USUARIO -p NOVO_BANCO < backup.sql

# PostgreSQL
pg_restore --no-owner --dbname=NOVA_DATABASE_URL backup.dump
```

> [!CAUTION]
> Comandos de importação podem sobrescrever tabelas existentes. Faça a primeira restauração em banco vazio e mantenha o arquivo original do backup intacto.

## 8. Testes obrigatórios

A migração somente estará pronta para a troca de domínio quando os testes abaixo forem concluídos no novo ambiente.

| Área | Teste mínimo | Aceite |
|---|---|---|
| Página pública | Abrir páginas, menus, imagens e formulários | Sem erros visuais ou links quebrados |
| Cadastro e login | Criar usuário, entrar, sair e redefinir senha | Sessão e e-mails funcionando |
| Banco | Criar, editar, consultar e excluir registro de teste | Dados persistem após reinício |
| Agenda/contratação | Executar o fluxo completo | Status e horários corretos |
| Pagamento/PIX | Usar ambiente de teste e validar retorno | Webhook registrado uma única vez |
| E-mail/WhatsApp | Enviar mensagens de teste | Remetente, links e conteúdo corretos |
| Segurança | Testar HTTPS, permissões e rotas administrativas | Nenhum acesso indevido |
| Desempenho | Abrir em computador e celular | Tempo de resposta aceitável |

### Comparação de integridade

- Total de tabelas e registros principais igual ao ambiente original;
- usuário mais antigo e registro mais recente presentes;
- quantidade e tamanho total dos arquivos conferidos;
- amostra de imagens, comprovantes e documentos aberta manualmente;
- logs sem erros recorrentes de banco, autenticação ou armazenamento.

## 9. Troca do domínio com baixo risco

A troca de DNS direciona os visitantes ao novo servidor. Ela deve ocorrer em horário de menor movimento e depois de reduzir o TTL, preferencialmente com antecedência.

1. Reduzir o TTL dos registros para 300 segundos, se o registrador permitir.
2. Definir uma janela curta de manutenção ou impedir novos registros durante a cópia final.
3. Gerar um backup final do banco e sincronizar os arquivos criados após o primeiro backup.
4. Importar o backup final no novo banco e repetir as contagens de integridade.
5. Alterar os registros A, AAAA ou CNAME conforme as instruções do novo provedor.
6. Confirmar a emissão do certificado HTTPS.
7. Atualizar `APP_URL`, CORS, callbacks de login e URLs de webhooks.
8. Testar o domínio em redes diferentes e acompanhar os logs.

> [!TIP]
> Se o site ainda usa somente o endereço `manus.space`, registre e configure um domínio próprio antes da migração. Isso permite trocar de servidor futuramente sem mudar o endereço divulgado aos usuários.

## 10. Plano de retorno

O plano de retorno permite desfazer a troca rapidamente caso apareça um erro crítico.

| Situação | Ação de retorno |
|---|---|
| Novo site não abre | Restaurar o registro DNS anterior |
| Login ou pagamentos falham | Suspender novos pedidos e retornar ao ambiente anterior |
| Dados divergentes | Interromper gravações, preservar logs e restaurar o backup validado |
| Problema apenas em uma integração | Reverter o webhook ou callback específico |

Mantenha o ambiente Manus sem alterações por pelo menos 7 a 14 dias após a troca, desde que isso seja possível e não gere conflito de gravação. Não permita que os dois bancos recebam dados diferentes simultaneamente.

## 11. Segurança após a migração

- Trocar todas as senhas e chaves utilizadas durante a migração;
- ativar autenticação em dois fatores no GitHub, provedor e registrador;
- manter o repositório privado quando houver código administrativo ou integrações sensíveis;
- configurar backup automático do banco e testar periodicamente a restauração;
- restringir portas, painel administrativo e acesso SSH;
- ativar logs, alertas de indisponibilidade e controle de custos;
- revisar política de privacidade e contratos com operadores de dados conforme a LGPD;
- excluir cópias temporárias que contenham dados pessoais após a validação.

## 12. Checklist final de aceite

- [ ] Pacote original exportado e preservado sem alterações.
- [ ] Repositório GitHub e backup Git completo criados.
- [ ] Banco e arquivos exportados, conferidos e protegidos.
- [ ] Novo ambiente implantado em endereço temporário.
- [ ] Cadastro, login, agenda, pagamento e comunicações testados.
- [ ] Contagens de registros e arquivos conferidas.
- [ ] Domínio e HTTPS funcionando no novo servidor.
- [ ] Webhooks e callbacks atualizados.
- [ ] Backup automático e monitoramento ativados.
- [ ] Plano de retorno documentado e registros DNS anteriores guardados.

## 13. Informações necessárias para a migração real

Para produzir os comandos e arquivos exatos do projeto, será necessário obter:

- pacote de código exportado do Manus ou acesso ao repositório atual;
- nome do provedor de destino escolhido;
- tipo do banco de dados e forma de acesso ao backup;
- lista de integrações utilizadas pelo site;
- domínio que será usado após a migração.

> **Próxima etapa:** com o pacote de código em mãos, faça uma análise técnica do projeto antes de contratar o servidor. Essa análise identifica o framework, as dependências, o banco e o procedimento exato de implantação.

## Referências

- [Manus — Publishing e Hosting Modes](https://manus.im/docs/website-builder/publishing)
- [Manus — Conexão de domínio e implantação própria](https://help.manus.im/en/articles/11711203-how-can-i-connect-the-website-created-by-manus-to-my-custom-domain)
- [Git — Documentação oficial](https://git-scm.com/docs)

---

Versão 1.0 — agosto de 2026.
