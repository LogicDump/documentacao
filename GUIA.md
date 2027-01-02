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

- **Locais:** o modelo padrão, Gemma 4, é baixado na instalação. Se ele não aparecer no chat, habilite-o em **Selecionar modelos**, na linha Local · LogicDump. Ollama e LM Studio são detectados quando estão em execução. O endereço do vLLM é informado na mesma tela.
- **Remotos:** requerem a chave de API do provedor, armazenada no Gerenciador de Credenciais do Windows. Em Configurações → Modelos de IA, o botão na linha do provedor abre a página em que a chave é criada. O texto e os anexos da conversa são enviados ao provedor selecionado.

### Provedores de IA

O quadro **Provedores de IA**, no alto da mesma tela, lista mais de 280 provedores em ordem de nome, com a opção de mostrar somente os que têm plano gratuito ou modelo de preço zero. Google Gemini, Groq e OpenRouter têm plano gratuito; preço zero no catálogo não garante gratuidade.

1. Na linha do provedor, abra o site ou a página da chave e crie a chave.
2. Selecione **Tenho a chave**, cole o código e selecione **Ativar**.
3. O LogicDump habilita alguns modelos, que passam a valer no chat e nos aplicativos, que usam IA ou podem ser usados por ela. Outros podem ser marcados na lista de provedores configurados.

Em alguns provedores a lista de modelos é pública, e uma chave inválida só é percebida na primeira conversa. Limites, preços e tratamento dos dados são definidos por cada provedor. A lista vem do catálogo aberto [models.dev](https://models.dev).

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
| `/imagem` | Cria, altera ou combina imagens |
| `/ajuda` | Exibe a ajuda |

A tecla `/` abre a lista completa. Ações que exigem autorização exibem um cartão de aprovação com a operação solicitada.

## Imagens

Instale o modelo em **Configurações → Modelos de IA → Imagens**. O download é de 8,1 GB (FLUX.3). Sem placa de vídeo com memória suficiente, cada imagem pode levar vários minutos.

- **Criar:** peça na conversa ou escreva `/imagem uma padaria ao amanhecer`.
- **Alterar:** selecione **Editar** na imagem e descreva a mudança.
- **Combinar:** anexe até três fotos e cite-as pelo número: `/imagem vista a modelo da imagem 1 com a jaqueta da imagem 2`. Duas fotos dão o melhor resultado. O pedido também pode mudar o lugar e a pose: `..., em pé numa vitrine de loja`. A pose nem sempre é seguida na primeira tentativa.
- **Tamanho:** `/imagem --16:9 ...` ou `/imagem --1920x1080 ...`. O máximo depende da placa de vídeo.
- **Refinar:** `/imagem --qualidade ...` leva cerca do dobro do tempo.
- **Copiar e salvar:** use os ícones abaixo da imagem. Clique nela para ampliar.

Estampas, rendas, textos e mãos são redesenhados pelo modelo e podem sair diferentes da foto. Confira a imagem antes de usar.

O LogicDump não cria nudez, cena sexual nem menor de idade com pouca roupa, e confere cada imagem no próprio computador antes de mostrá-la. A conferência pode errar. Lingerie e roupa de banho são aceitas em manequim, em modelo inventada ou só a peça, mas não na foto de uma pessoa. Se a modelo da foto foi criada por IA e não existe, acrescente `--modelo-ia` ao `/imagem`.

A imagem é sempre gerada no computador, e as fotos anexadas ao `/imagem` não são enviadas ao modelo da conversa. Se o pedido for feito na conversa com um modelo remoto, o texto é enviado ao provedor desse modelo.

O FLUX.3 tem licença própria, com condições para uso comercial e divulgação, mostradas antes do download. Use fotos de pessoas somente com autorização.

## Aplicativos

1. Abra **Configurações → Aplicativos → Catálogo Oficial** e selecione **Verificar atualizações**.
2. Nos aplicativos gratuitos, selecione **Instalar**.
3. Nos aplicativos comerciais, indicados por **Requer liberação**, selecione **Copiar ID** e envie o ID da instalação para contato@logicdump.com.br. Após a liberação, verifique as atualizações novamente.

## Extensão do Themis para o Chrome

O Themis usa uma extensão do Google Chrome para baixar os autos no e-SAJ (TJSP, TJCE, TJMS, TJAC, TJAL e TJAM) e no eproc (TRF2, TRF4, TRF6 e tribunais estaduais e militares que usam o sistema). **A captura no eproc é experimental:** confira as peças importadas com as do tribunal. No eproc, as peças que só existem como página, em geral despachos e decisões, são convertidas em PDF a partir do texto, com indicação no rodapé; o documento original permanece no eproc. Áudio, vídeo e imagem não são baixados, e a extensão informa a quantidade. A extensão acompanha o aplicativo, não está na Chrome Web Store e é carregada manualmente. Processos de outras origens podem ser importados em PDF, sem a extensão.

### Instalar a extensão

1. No Themis, abra a aba **Processos**, selecione o ícone **Importar processo**, ao lado de Arquivados, e depois **Extensão do Chrome**.
2. No Chrome, abra `chrome://extensions` e ative o **Modo do desenvolvedor**, que deve permanecer ativado.
3. Selecione **Carregar sem compactação** e informe a pasta exibida pelo Themis.
4. Aguarde o Themis exibir **Instalada e ativa**. A ligação com o Chrome é configurada automaticamente.

### Baixar um processo

1. No Chrome, entre no sistema do tribunal com o seu acesso. No e-SAJ, abra a **Pasta Digital** do processo; no eproc, abra a página do processo.
2. Selecione **Sincronizar no LogicDump**, no alto da página, e aguarde a confirmação.
3. O processo aparece na lista do Themis. Para buscar peças novas, repita a sincronização.

### Atualizar a extensão

A extensão acompanha as atualizações do Themis e se recarrega automaticamente quando a página do tribunal é aberta, nunca durante uma sincronização. Se a página solicitar, recarregue-a com F5. O **Modo do desenvolvedor** do Chrome deve permanecer ativado; sem ele, o Chrome desativa a extensão.

Se o Themis exibir **Atualizar extensão do Chrome**, abra `chrome://extensions` e selecione o ícone de recarregar da **LogicDump Legal Bridge**. Esse procedimento é necessário uma única vez, para as extensões instaladas antes da atualização automática.

### Dados da extensão

A extensão usa a sessão aberta pelo usuário no tribunal e envia os autos ao Themis no próprio computador. O tratamento dos dados está descrito na [política de privacidade](PRIVACIDADE.md).

## Atualização e remoção

As novas versões são indicadas no Catálogo Oficial. O desinstalador preserva a pasta `data` e os dados dos aplicativos; para removê-los, exclua a pasta após a desinstalação.

## Solução de problemas

| Situação | Procedimento |
|---|---|
| Provedor "Não detectado" | Inicie o Ollama ou o LM Studio e atualize a lista |
| Nenhum modelo na lista | Atualize a lista e verifique a chave e a conexão |
| Chave recusada | Gere uma nova chave no site do provedor |
| Botão **Sincronizar no LogicDump** ausente | Verifique se a extensão está ativa em `chrome://extensions` e recarregue a página do tribunal |
| Extensão informa "Themis Bridge Offline" | No Themis, abra **Importar processo → Extensão do Chrome**, que verifica e refaz a ligação. Se o aviso continuar, reinicie o Chrome |
| Resposta local lenta | Use um modelo menor ou um serviço remoto |
