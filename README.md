# LogicDump

**Plataforma desktop para Windows que reúne modelos de inteligência artificial e aplicativos especializados em um único ambiente.**

O LogicDump administra modelos, permissões, credenciais e contexto. Os aplicativos podem ser usados pelo usuário, na interface de cada um, e pela IA, por meio das funções que eles disponibilizam.

[Site](https://logicdump.com.br) · [Download](https://logicdump.com.br/baixar) · [Documentação](GUIA.md) · [Privacidade](PRIVACIDADE.md)

[![Tela inicial do LogicDump: conversa no centro e aplicativos na barra lateral](https://logicdump.com.br/telas/inicio.webp)](https://logicdump.com.br)

## Funcionamento

1. **Modelo.** A conversa usa um modelo executado no computador ou um serviço remoto, com a chave do usuário. O modelo local padrão, Gemma 4, é baixado na instalação e não requer conta nem chave.
2. **Contexto.** A conversa pode ser vinculada a uma pasta de trabalho ou a um aplicativo.
3. **Execução.** A IA responde e aciona as funções da plataforma e dos aplicativos. Operações que exigem autorização exibem um cartão de aprovação com a ação solicitada.
4. **Dados.** Com um modelo remoto, o texto e os anexos da conversa são enviados ao provedor selecionado. Com um modelo local, o processamento ocorre no computador.

## Plataforma

| Recurso | Descrição |
|---|---|
| **Modelos locais** | llama.cpp, Ollama, LM Studio e vLLM. |
| **Modelos remotos** | Mais de 280 provedores, entre eles OpenAI, Anthropic, Google Gemini, Groq, OpenRouter e serviços compatíveis com a API da OpenAI, com credencial do usuário. |
| **Arquivos** | Leitura, criação e edição na pasta vinculada à conversa. |
| **Terminal** | Execução mediante aprovação de cada comando ou, por opção do usuário, automática por pasta. |
| **Privacidade** | Substituição de identificadores, como CPF, nomes e telefones, antes do envio a provedores externos. A detecção não é infalível. |
| **Voz** | Transcrição e síntese de fala no computador. |
| **Integração** | Servidores MCP locais e remotos e tarefas agendadas. |
| **Armazenamento** | Conversas, memória e configurações no computador. Chaves de API no Gerenciador de Credenciais do Windows. |

## Aplicativos

Cada aplicativo é independente, com interface, dados e regras de domínio próprios.

### Gratuitos

| Aplicativo | Função |
|---|---|
| [**Mensagens**](https://logicdump.com.br/mensagens) | Cliente unificado de WhatsApp e Telegram. A conexão com o WhatsApp não é oficial. |
| [**Office**](https://logicdump.com.br/office) | Integração da IA com os editores ArtCraft, instalados separadamente. |
| [**Decisions**](https://logicdump.com.br/decisions) | Perguntas de sim ou não e de alternativas sobre vários textos de uma vez. |
| [**AppStudio**](https://logicdump.com.br/appstudio) | Criação e teste de aplicativos para a plataforma. |
| [**Firmware Studio**](https://logicdump.com.br/firmware-studio) | Desenvolvimento, compilação e gravação de firmware para ESP32 e ESP8266. |
| [**TrainModel**](https://logicdump.com.br/trainmodel) | Treinamento local de modelos (LoRA/QLoRA) e exportação em GGUF. |
| [**Skill Optimizer**](https://logicdump.com.br/skill-optimizer) | Otimização de instruções e prompts com avaliação por casos de teste. |

### Comerciais

| Aplicativo | Função |
|---|---|
| [**Themis**](https://logicdump.com.br/themis) | Organização, consulta e análise de processos judiciais, com referência ao documento de origem. |
| [**Daedalus**](https://logicdump.com.br/daedalus) | Concepção de projetos residenciais sobre modelo BIM/IFC e topografia do terreno. |
| [**FlowLine**](https://logicdump.com.br/flowline) | Simulação de processos por eventos discretos e comparação de cenários. |
| [**Vendas IA**](https://logicdump.com.br/vendas-ia) | Gestão de varejo: produtos, estoque, caixa e etiquetas. |

## Instalação

1. Baixe o instalador em [logicdump.com.br/baixar](https://logicdump.com.br/baixar).
2. Confira o SHA-256 publicado na mesma página. O instalador não possui assinatura digital, e o Windows pode exibir um aviso.
3. Execute o instalador e aguarde o download dos modelos.

O procedimento completo, a criação de chaves de API e a instalação de aplicativos estão na [documentação](GUIA.md).

## Requisitos

Windows 64 bits e cerca de 8 GB livres em disco para a instalação com o modelo local padrão. A instalação requer conexão com a internet. O desempenho dos modelos locais depende da memória e do processamento disponíveis.

## Licenciamento

O LogicDump é software proprietário. A plataforma e os aplicativos gratuitos podem ser usados sem licença. Os aplicativos comerciais exigem licença por instalação. Serviços externos de IA são contratados diretamente com cada provedor.

Contato: [contato@logicdump.com.br](mailto:contato@logicdump.com.br)

## Repositório

Este repositório contém a documentação pública do LogicDump. O código-fonte não é distribuído.

| Documento | Conteúdo |
|---|---|
| [GUIA.md](GUIA.md) | Instalação, modelos de IA, aplicativos e solução de problemas |
| [PRIVACIDADE.md](PRIVACIDADE.md) | Tratamento de dados pessoais |

© LogicDump. Todos os direitos reservados. Componentes de terceiros são regidos por suas próprias licenças.
