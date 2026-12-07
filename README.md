# Smart Harpia
 
Sistema IoT de monitoramento de fluxo de pessoas em espaços públicos, desenvolvido na Incubadora do Instituto Federal do Paraná (IFPR), Campus Paranaguá.
 
O projeto detecta a presença de pessoas em um ambiente a partir dos sinais Wi-Fi emitidos por seus dispositivos móveis, sem câmeras e sem interação do usuário. Os dados são transmitidos em tempo real para uma API e visualizados em uma interface web com mapa, histórico e relatórios de movimentação.
 
Os resultados foram publicados na revista científica **ALBA – ISFIC Research and Science Journal** (ISSN 3006-2470), v. 1, n. 2, nov/2023, p. 3–12.
📄 [Ler o artigo](https://alba.ac.mz/index.php/alba/article/view/182)
 
---
 
## O problema
 
Gestores públicos precisam saber quantas pessoas circulam por um determinado espaço, em que horários e por quanto tempo permanecem. Essa informação orienta desde a alocação de recursos até o manejo de unidades de conservação. Na prática, porém, essa contagem costuma ser manual, cara e imprecisa.
 
O Smart Harpia propõe uma alternativa de baixo custo: um sensor autônomo que estima a presença de pessoas a partir dos dispositivos móveis que carregam.
 
---
 
## Como funciona
 
O sistema é dividido em três camadas independentes:
 
```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│      MDev       │      │       API       │      │       Web       │
│   ESP32 · C/C++ │─────▶│ AdonisJS · TS   │◀────▶│    Next.js      │
│                 │ HTTP │                 │      │                 │
│ Captura MACs em │      │ REST · Auth por │      │ Mapa, tempo real│
│ modo promíscuo  │      │ token           │      │ e relatórios    │
└─────────────────┘      └────────┬────────┘      └─────────────────┘
                                  │ Lucid ORM
                                  ▼
                         ┌─────────────────┐
                         │      MySQL      │
                         └─────────────────┘
```

O módulo de hardware conversa com a API por três rotas HTTP, definidas em [`start/routes.ts`](start/routes.ts) e tratadas em [`LogsController`](app/Controllers/Http/LogsController.ts) e [`MdevsController`](app/Controllers/Http/MdevsController.ts):

| Rota | O que faz |
| ---- | --------- |
| `POST /logs/in` | Registra a entrada de um MAC (`macAddress`, `mdevId`). Cria o dispositivo se ele ainda não existir para aquele MDev. |
| `PUT /logs/out` | Fecha o log aberto daquele MAC, gravando o horário de saída (`leavedAt`). |
| `POST /mdevs/:id` | Reinicia o MDev: fecha todos os logs ainda abertos dele e os marca como `reseted`. |

Do lado da Web, `GET /logs/mdev/:id?realtime=true` lista os dispositivos presentes (logs ainda sem saída) e `GET /logs/mdev/:id/report` agrega, direto em SQL, a contagem de dispositivos únicos por hora usada nos relatórios.
 
### MDev — módulo de hardware
 
Duas placas ESP32 operando em papéis distintos:
 
- **Listener**: opera a interface Wi-Fi em modo promíscuo, monitorando os pacotes do ar e extraindo os endereços MAC dos dispositivos ao alcance.
- **Receiver**: mantém a conexão com a internet, gerencia uma tabela local dos MACs vistos e comunica a API. Cada MAC carrega um *time-to-live*; quando expira sem novas detecções, o dispositivo é considerado como tendo saído do ambiente e a API é notificada.
A separação em duas placas resolve uma limitação prática: o modo promíscuo e a conexão Wi-Fi comum não convivem bem no mesmo rádio.
 
### API
 
REST em AdonisJS e TypeScript. Responsável por autenticação, persistência dos registros de entrada e saída, agregação dos dados e geração de relatórios. Modelo relacional com 9 tabelas cobrindo instituições, locais, dispositivos de hardware, dispositivos detectados, logs e tokens.
 
A autenticação usa tokens opacos guardados no banco (guard `oat` do `@adonisjs/auth`, ver [`config/auth.ts`](config/auth.ts)), com login por e-mail e senha ou por conta Google (`@adonisjs/ally`), e as permissões por instituição ficam em [`start/bouncer.ts`](start/bouncer.ts). Há também recuperação de senha por e-mail (`@adonisjs/mail`).

Deploy no Google App Engine ([`app.yaml`](app.yaml), runtime Node.js 18). A documentação das rotas é gerada com Swagger (ver [Documentação da API](#documentação-da-api)).
 
### Web
 
Interface em Next.js com autenticação, visualização em mapa dos sensores e seu raio de alcance, listagem em tempo real dos dispositivos presentes, histórico de permanência e relatórios com recortes diário, semanal e mensal.
 
---
 
## Decisões técnicas relevantes
 
**Distinguir pessoas de equipamentos.** Nem todo dispositivo com Wi-Fi ativo é um celular no bolso de alguém — impressoras, lâmpadas inteligentes e roteadores também aparecem. A primeira abordagem foi filtrar os MACs pelo prefixo de fabricante (OUI).
 
**Contornar o MAC randomization.** Smartphones Android e iOS modernos mascaram o endereço MAC ao sondar redes, justamente para impedir esse tipo de rastreamento. Isso quebra a filtragem por fabricante. A solução foi inverter a lógica: um MAC *sem* fabricante identificável é, com alta probabilidade, um smartphone aplicando randomização — e portanto uma pessoa. Os equipamentos fixos, que não randomizam, seguem identificáveis pelo OUI.
 
**Privacidade por design.** O sistema não coleta conteúdo de tráfego, apenas identificadores de presença. Além disso, expõe uma página pública onde qualquer pessoa pode informar um endereço MAC e removê-lo da base, sem precisar de conta. Na API isso é a rota pública `POST /devices/:macAddress` ([`DevicesController.deleteMacByMac`](app/Controllers/Http/DevicesController.ts)), que substitui o MAC armazenado por um texto aleatório: o endereço deixa de existir na base, mas a contagem histórica de presença continua consistente.
 
---
 
## Validação em ambiente real
 
O sistema foi submetido a teste de estresse durante o **Anime IFPR 2023**, evento aberto realizado no campus. Durante toda a duração do evento a solução operou sem interrupções, registrando um pico de **709 dispositivos únicos em uma única hora**.
<!-- TODO: confirmar a fonte do pico de 709 dispositivos/hora (está no artigo da ALBA? em algum relatório exportado?) e linkar. -->

 
Além do teste de carga, foram conduzidos testes de usuário ao longo do desenvolvimento para avaliar corretude e facilidade de uso.
 
---
 
## Stack
 
| Camada   | Tecnologias                          |
| -------- | ------------------------------------ |
| Firmware | C, C++, ESP32, PlatformIO            |
| Backend  | AdonisJS 5, TypeScript, Lucid ORM, MySQL, Swagger |
| Frontend | Next.js, React                       |
| Infra    | Google Cloud (App Engine, Node.js 18) |
| Design   | Figma                                |
 
---
 
## Repositórios
 
- **API** — [smart-harpia-api](https://github.com/angelonetho/smart-harpia-api)
- **Web** — [smart-harpia-web](https://github.com/angelonetho/smart-harpia-web)
- **Firmware** — [MDev-Receiver](https://github.com/angelonetho/MDev-Receiver)
<!-- TODO: o firmware da placa Listener está publicado em algum repositório? Se sim, linkar aqui. -->

---

## Como rodar

Pré-requisitos: Node.js 18 (o runtime usado no deploy) e um servidor MySQL.

```bash
npm install
cp .env.example .env
node ace generate:key      # gera o APP_KEY; cole o valor no .env
```

Preencha o `.env`. As variáveis validadas na inicialização estão em [`env.ts`](env.ts); o restante é lido em [`config/`](config):

| Variáveis | Para quê |
| --------- | -------- |
| `HOST`, `PORT`, `NODE_ENV`, `APP_KEY`, `APP_NAME`, `DRIVE_DISK` | Servidor AdonisJS |
| `DB_CONNECTION`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DB_NAME` | Conexão MySQL ([`config/database.ts`](config/database.ts)) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` | Envio do e-mail de recuperação de senha ([`config/mail.ts`](config/mail.ts)) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`, `CALLBACK_REDIRECT_URL` | Login com Google ([`config/ally.ts`](config/ally.ts)) |

`APP_NAME` é exigido por `env.ts` mas não aparece no `.env.example`; acrescente-o.

Depois crie as tabelas, popule o banco e suba o servidor:

```bash
node ace migration:run     # database/migrations: as 9 tabelas
node ace db:seed           # database/seeders: instituição inicial e usuário administrador
npm run dev                # http://localhost:3333 (com hot reload)
```

Para produção: `npm run build` e `npm start` (roda `build/server.js`).

<!-- TODO: confirmar se a suíte em tests/ (Japa, `node ace test`) ainda passa antes de documentá-la aqui. -->

---

## Documentação da API

A documentação é escrita em OpenAPI 3 nos arquivos YAML de [`docs/swagger/`](docs/swagger), um por recurso (instituições, usuários, sessões, locais, MDevs, dispositivos, logs, recuperação de senha e debug), e montada pelo `adonis5-swagger` ([`config/swagger.ts`](config/swagger.ts)).

Com o servidor rodando:

- **Swagger UI:** `http://localhost:3333/docs`
- **Especificação JSON:** `http://localhost:3333/swagger.json`

Em produção a especificação é servida a partir do arquivo [`docs/swagger.json`](docs/swagger.json), gerado com `node ace swagger:generate`. As rotas protegidas usam `Authorization: Bearer <token>`, com o token obtido em `POST /sessions`.

<!-- TODO: se a documentação estiver publicada em uma URL pública, linkar aqui. -->

---
 
## Processo
 
O desenvolvimento seguiu três fases: levantamento de requisitos, modelagem e implementação.
 
O levantamento foi conduzido com um cliente real — docente pesquisador da área de gestão ambiental — resultando em 10 regras de negócio e a especificação de requisitos funcionais e não-funcionais. A modelagem produziu diagramas de caso de uso, dicionário de dados, diagrama de classes, fluxogramas de API e firmware, modelo de banco e protótipos de tela.
 
🎨 [Protótipos e guideline de estilo no Figma](https://www.figma.com/file/TvTWUWCfLfaUPMQAnBo6em/)
 
---
 
## Autoria
 
Desenvolvido por **Angelo Andrioli Netho**, sob orientação dos professores Gil Eduardo de Andrade e Leandro Angelo Pereira (IFPR Campus Paranaguá). Angelo é o único autor do código desta API, da interface web e do firmware Receiver, conforme o histórico dos três repositórios.
 
**Como citar:**
 
> NETHO, A. A.; ANDRADE, G. E. de; PEREIRA, L. A. A Internet das Coisas (IoT) na gestão ambiental de cidades inteligentes: apresentação do projeto Smart Harpia como estudo de caso. *ALBA – ISFIC Research and Science Journal*, v. 1, n. 2, p. 3–12, 2023.

---

## Licença

Distribuído sob a licença [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.pt_BR). Veja o arquivo [LICENCE](LICENCE).
