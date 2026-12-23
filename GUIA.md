# Documentação

## Instalação

1. Baixe o instalador em [logicdump.com.br/baixar](https://logicdump.com.br/baixar).
2. Verifique a integridade do arquivo. O código exibido pelo comando deve ser igual ao SHA-256 publicado na página de download:

   ```powershell
   Get-FileHash .\LogicDump-Setup-*.exe
   ```

3. Execute o instalador. Ele não possui assinatura digital, e o Windows pode exibir o aviso "O Windows protegeu o computador". Com o SHA-256 conferido, selecione **Mais informações → Executar assim mesmo**. Se o código for diferente, não execute o arquivo.
4. Selecione **Somente para mim**, que não requer administrador, ou **Para todos os usuários**.
5. Aguarde o download dos modelos. O modelo local padrão tem cerca de 6 GB. Em caso de falha, use o atalho **Baixar modelo Gemma** no menu Iniciar.

## Identificação

Na primeira abertura, o LogicDump solicita a identificação do usuário, usada no licenciamento e no suporte. Há duas formas:

- **Entrar com Google**, com confirmação do e-mail;
- preenchimento de nome e e-mail, com telefone opcional.

A identificação é opcional: **Agora não** fecha a tela. Os dados podem ser alterados em **Configurações → Identificação → Editar**. O tratamento desses dados está descrito na [política de privacidade](PRIVACIDADE.md).

## Modelos de IA

A configuração fica em **Configurações → Modelos de IA**.

- **Locais:** o modelo padrão, Gemma 4, é baixado na instalação. Se ele não aparecer no chat, habilite-o em **Selecionar modelos**, na linha Local · LogicDump. Ollama e LM Studio são detectados quando estão em execução.
- **Remotos:** requerem a chave de API do provedor, armazenada no Gerenciador de Credenciais do Windows. Em Configurações → Modelos de IA, o botão na linha do provedor abre a página em que a chave é criada. O texto e os anexos da conversa são enviados ao provedor selecionado.

### Criar a chave do Gemini

A chave é criada em [aistudio.google.com/api-keys](https://aistudio.google.com/api-keys). O Google oferece um plano gratuito, com modelos e limites de uso definidos por ele, para maiores de 18 anos.

1. No LogicDump, abra **Configurações → Modelos de IA**.
2. Na linha do Google Gemini, selecione **Criar chave gratuita**. A página do Google abre no navegador.
3. Entre com uma conta Google e aceite os termos. No primeiro acesso, o Google costuma criar uma chave automaticamente; se não houver nenhuma, crie uma. Copie o código.
4. Cole o código no campo da linha do Gemini e selecione **Salvar**.
5. Em **Selecionar modelos**, na mesma linha, habilite ao menos um modelo.
6. No chat, escolha o modelo no seletor da caixa de texto.

No plano gratuito, o Google pode usar o conteúdo enviado para melhorar os produtos dele, inclusive com leitura por revisores. Não envie dados sigilosos. A chave é pessoal e não deve ser compartilhada.

## Conversa

| Comando | Função |
|---|---|
| `/modelo` | Seleciona o modelo |
| `/pasta` | Define a pasta de trabalho da conversa |
| `/ferramentas` | Exibe as ferramentas disponíveis |
| `/ajuda` | Exibe a ajuda |

A tecla `/` abre a lista completa. Ações que exigem autorização exibem um cartão de aprovação com a operação solicitada.

## Aplicativos

1. Abra **Configurações → Aplicativos → Catálogo Oficial** e selecione **Verificar atualizações**.
2. Nos aplicativos gratuitos, selecione **Instalar**.
3. Nos aplicativos comerciais, indicados por **Requer liberação**, selecione **Copiar ID** e envie o ID da instalação para contato@logicdump.com.br. Após a liberação, verifique as atualizações novamente.

## Atualização e remoção

As novas versões são indicadas no Catálogo Oficial. O desinstalador preserva a pasta `data` e os dados dos aplicativos; para removê-los, exclua a pasta após a desinstalação.

## Solução de problemas

| Situação | Procedimento |
|---|---|
| Provedor "Não detectado" | Inicie o Ollama ou o LM Studio e atualize a lista |
| Nenhum modelo na lista | Atualize a lista e verifique a chave e a conexão |
| Chave recusada | Gere uma nova chave no site do provedor |
| Resposta local lenta | Use um modelo menor ou um serviço remoto |
