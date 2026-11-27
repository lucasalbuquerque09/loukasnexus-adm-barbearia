# Painel Barbearia

Painel web administrativo para gerenciar agenda, clientes, vendas, despesas e configurações da barbearia. A interface está em português e pode ser instalada como Progressive Web App (PWA).

## Funcionalidades

- **Agenda:** consultar agendamentos por profissional e data, criar e administrar horários.
- **Relatórios:** consultar faturamento e vendas, gerar gráficos e registrar despesas.
- **Clientes / Barbearia Club:** gerenciar clientes, membros e pagamentos.
- **PDV / Produtos:** manter produtos e registrar vendas.
- **Contas a pagar:** organizar despesas e vencimentos.
- **Link de agendamento:** acessar e compartilhar o site de reservas configurado.
- **Configurações:** manter profissionais, serviços e horários.
- **PWA:** instalar o painel em dispositivos compatíveis e carregar os arquivos locais da interface pelo cache.

## Tecnologias

- HTML, CSS e JavaScript puro com ES Modules.
- Firebase Authentication, Cloud Firestore e Firebase Storage, usando Firebase JavaScript SDK 10.12.2 via CDN.
- Chart.js e Boxicons via CDN.
- Web App Manifest e Service Worker, sem etapa de build ou dependências npm no projeto.

## Arquivos principais

| Arquivo | Responsabilidade |
| --- | --- |
| `index.html` | Estrutura das telas, abas e modais do painel. |
| `style.css` | Estilos e layout responsivo. |
| `firebase.js` | Inicialização do Firebase, autenticação, estado compartilhado e navegação entre abas. |
| `agenda.js` | Fluxos da agenda e reservas. |
| `relatorios.js` | Relatórios, gráficos e despesas da aba de relatórios. |
| `clientes.js` | Clientes e Barbearia Club. |
| `pdv.js` | Produtos e vendas do PDV. |
| `contasapagar.js` | Contas e vencimentos a pagar. |
| `configuracoes.js` | Profissionais, serviços e configurações de horários. |
| `manifest.webmanifest` | Nome, ícones e configuração de instalação do PWA. |
| `service-worker.js` | Cache dos arquivos locais do painel. |
| `regras.md` | Modelo de regras para Firestore e Storage. |

## Requisitos

- Um navegador moderno.
- Um projeto Firebase configurado para Web com Authentication, Cloud Firestore e Storage ativados.
- Um servidor local para desenvolvimento. Não abra `index.html` diretamente por `file://`, pois os módulos JavaScript e o service worker precisam de um servidor.

## Configuração do Firebase

1. No Firebase Console, crie ou selecione o projeto que será usado pelo painel.
2. Registre um app Web nas configurações do projeto e copie o objeto `firebaseConfig`.
3. Em `firebase.js`, preencha os campos vazios em `firebaseConfig` com os valores desse app. Se houver um site de agendamento integrado, configure nele o mesmo projeto e as mesmas coleções necessárias.
4. Ative **Authentication → Sign-in method → E-mail/senha** e crie o usuário administrador.
5. Ative o Cloud Firestore e o Firebase Storage.
6. Revise `regras.md`: use o mesmo e-mail de administrador nas regras do Firestore, nas regras do Storage e na constante `ALLOWED_EMAIL` em `firebase.js`. O arquivo `regras.md` tem um marcador de exemplo para o e-mail do Storage que deve ser substituído antes de publicar as regras.
7. Publique as regras no Firebase Console.

O `firebaseConfig` aparece no código enviado ao navegador; isso é esperado em apps Firebase Web. Ele não substitui regras de segurança. Restrinja leituras e gravações pelas regras do Firestore e do Storage e mantenha a autenticação do administrador configurada corretamente.

## Executar localmente

No terminal, na pasta do projeto, use uma das opções:

```bash
# Python
python -m http.server 5500
```

No Windows, se o comando `python` não estiver disponível, tente:

```powershell
py -m http.server 5500
```

Ou use um servidor estático como Live Server no VS Code. Depois abra `http://localhost:5500` (ou o endereço mostrado pelo servidor). O service worker pode ser usado em `localhost`; em produção, publique o painel por HTTPS.

## Instalar como PWA

1. Publique o site em HTTPS ou execute-o em `localhost`.
2. Abra o endereço no navegador compatível.
3. Use **Instalar aplicativo** no menu do navegador ou **Adicionar à tela inicial** no celular.

O service worker mantém em cache os arquivos locais listados em `service-worker.js` e pode exibir a página inicial sem rede. Para atualizar o cache junto com uma nova versão publicada, incremente `CACHE_NAME` nesse arquivo.

### Limites do modo offline

O cache cobre os arquivos locais da interface. Autenticação, Firestore, Storage e recursos carregados de CDNs (como Firebase SDK, Chart.js, fontes e Boxicons) dependem de conexão. Portanto, o painel não oferece uso offline completo nem sincronização de alterações feitas sem internet.

## Coleções Firestore usadas pelo painel

Os nomes abaixo refletem as chamadas encontradas no código. Coleções como reservas são dinâmicas e dependem do campo `colecao` de cada profissional.

| Coleção ou caminho | Uso |
| --- | --- |
| `profissionais` | Cadastro de profissionais. |
| `servicos` | Serviços oferecidos. |
| `config/horarios`, `config/semana`, `config/excecoes/dias` | Horários de funcionamento e exceções. |
| `profissionais/{id}/excecoes` | Exceções específicas de um profissional. |
| `reservas_{profissional}` | Agendamentos; o sufixo é definido pela configuração do profissional. |
| `produtos` | Produtos do PDV. |
| `pdv_sales` | Vendas registradas no PDV e usadas nos relatórios. |
| `raclub_clients`, `raclub_payments` | Clientes e pagamentos do Barbearia Club. |
| `barbearia_expenses` | Despesas registradas e consultadas pela aba Relatórios. |
| `contas_apagar` | Contas a pagar. |

Confirme as regras de segurança para cada caminho usado pelo painel e por qualquer site integrado. Renomear uma coleção no código não move os documentos que já existem na coleção antiga.

## Publicação

Como o projeto é estático, publique os arquivos mantendo a estrutura de pastas em uma hospedagem que ofereça HTTPS, por exemplo Firebase Hosting, Netlify ou Vercel. Confira se `index.html`, `manifest.webmanifest`, `service-worker.js` e a pasta `assets/icons` estão disponíveis na raiz publicada. Depois, valide a instalação e a atualização do service worker no navegador.
