# Política de privacidade do IMUNIXX

Última atualização: 25 de dezembro de 2026 (preferências e arquivos na sincronização)

O IMUNIXX é um aplicativo para Windows e Android que organiza ideias,
planejamento, produção e distribuição de conteúdo. Ele foi feito para funcionar
no seu aparelho, sem conta e sem servidor nosso.

## Quais dados o app guarda
Tudo o que você escreve no app: ideias, conteúdos, roteiros, séries, revisões,
experimentos, datas, metas, sessões de trabalho, perfil de criador e
configurações. As capas que você analisa são lidas no seu computador; o app
guarda só uma prévia pequena. Dos seus vídeos e imagens, o app guarda só o
caminho do arquivo (no computador) ou a referência que o Android dá ao arquivo
escolhido (no celular), nunca uma cópia. Esses dados ficam **somente no seu
aparelho**, em um banco de dados local, junto com os backups que o próprio app
faz. Não temos acesso a eles.

## O que é enviado pela internet
- **Nada sobre você ou seus conteúdos, a menos que você conecte uma IA e peça,
  ligue a sincronização com o seu Google Drive ou envie um vídeo ao TikTok**
  (as três são opcionais e vêm desligadas).
  O app não tem telemetria, anúncios, rastreamento nem análise de uso.
- A versão baixada do GitHub consulta, se você permitir, o arquivo público de
  versões no GitHub para saber se existe atualização. É um download comum: nenhum
  dado seu vai junto. A versão da Microsoft Store não faz isso; quem atualiza é a
  própria Loja.
- Ao abrir e a cada 3 horas, o app baixa deste repositório o arquivo público
  `feed/imunixx.json`, com os destaques da Comunidade e a vitrine do mês da Loja.
  Nenhum dado seu vai junto. Dá para desligar em Configurações → Geral.
- **Candidatura à Comunidade** (só quando você toca em "Enviar minha
  candidatura", depois de ver o que vai): nome, @, nicho, foto (se houver), os
  números do mês e um código curto do aparelho vão para o canal da comunidade
  do IMUNIXX no Discord. Nenhuma ideia, roteiro ou conteúdo seu é enviado.
- Links como "Enviar sugestão" abrem o seu navegador. O que você escrever lá segue
  a política do GitHub.

## Conexões de IA (opcionais)
A IA vem desligada. Você pode conectar um provedor em **Configurações → Conexões
de IA**:
- **OpenRouter**, com login no navegador;
- **Ollama**, que roda no seu próprio computador;
- **OpenAI, Anthropic ou Google Gemini**, com a sua própria chave.

Como funciona:
- **Só quando você clica.** Nada é enviado em segundo plano.
- **Você vê o que sai.** Antes de cada envio, o app mostra o que vai: por exemplo,
  o título, a descrição e o roteiro de um conteúdo e campos do seu perfil (nicho,
  público, estilo, temas a evitar). Na primeira vez para cada provedor, o app pede
  o seu consentimento, que pode ser retirado nas configurações.
- **Direto para o provedor.** O pedido sai do seu computador e vai direto ao
  provedor escolhido. Nada passa por servidor nosso, que não existe. O que o
  provedor faz com o pedido segue a política de privacidade dele. Com o Ollama,
  nada sai do computador.
- **Assistente.** A conversa com a IA segue as mesmas regras: você marca o que a
  IA pode ver (perfil, conteúdos, ideias, agenda ou um conteúdo inteiro) e o app
  mostra tudo antes de enviar. As conversas ficam no seu aparelho (e na sua
  sincronização, se você ligar). Quando a IA sugere criar ou mudar algo, nada é
  aplicado sem você tocar no botão.
- **Credenciais no cofre do sistema.** Chaves e logins ficam no Gerenciador de
  Credenciais do Windows ou, no celular, cifrados pelo Android Keystore, nunca no
  banco de dados, nos backups ou nos registros do app. Senhas de contas nunca são
  pedidas.
- **Sem conectar nada: "usar o app da sua IA".** Em cada botão de IA, o app pode
  só copiar o pedido para você colar no ChatGPT, Gemini, Claude ou Copilot que já
  usa. Nesse caso o IMUNIXX não envia nada: quem leva o pedido é você, e a
  resposta que você cola de volta fica no app.
- **Custos são entre você e o provedor.** O provedor pode cobrar pelo uso, conforme
  o plano que você tiver lá.

## Desflopa: vídeo e prints
O vídeo e os prints de resultados que você escolhe no Desflopa são lidos só no
aparelho, inclusive a leitura dos números do print (OCR), que roda dentro do app.
Eles não são enviados nem guardados: a Autópsia guarda só as medições e o que
você digitou.

## No Android
- Os dados ficam no armazenamento privado do app, que outros apps não leem.
- **Arquivos que você escolhe** (vídeos, imagens, capas): o seletor do Android
  dá ao app permissão de leitura só para o arquivo escolhido. O app guarda a
  referência e essa permissão, nunca uma cópia, e não lê nenhum outro arquivo
  do celular. Você pode retirar a permissão removendo o arquivo da biblioteca ou
  desinstalando o app.
- **Imagens que o app cria** (slides de carrossel exportados) vão para a sua
  galeria, no álbum **IMUNIXX** (pasta Imagens/IMUNIXX). Exportações de dados
  vão para **Download/IMUNIXX**. Outros apps podem abrir essas pastas.
- **Enviar para o TikTok** e **Compartilhar**, no celular, usam o
  compartilhamento do próprio Android: o arquivo é entregue ao app que você
  escolher (o app do TikTok, por exemplo), e o que acontece depois segue a
  política desse app. O IMUNIXX do celular não faz login no TikTok e não envia
  nada ao TikTok por conta própria.
- As conexões de IA funcionam como no computador; as chaves ficam cifradas pelo
  Android Keystore. O Ollama não aparece no celular.
- Atualizações no celular: se você permitir, o app consulta o arquivo público de
  versões no GitHub. Ao tocar em **Atualizar**, ele baixa o instalador (APK) da
  nova versão do GitHub, faz um backup e abre o instalador do Android; é um
  download comum, nenhum dado seu vai junto. O Android pede a sua permissão para
  o IMUNIXX instalar apps.

## Publisher e Creator Analytics
- O **Publisher** prepara e confere as publicações no seu aparelho. Ao concluir,
  ele copia o texto e abre a página oficial de envio da rede no navegador; o
  envio é feito por você, na sua conta, e segue a política da rede. O app não
  publica nada em seu nome. Para o TikTok, ele também pode enviar o vídeo como
  rascunho (veja a seção TikTok).
- O **Creator Analytics** lê só os relatórios (CSV) que você baixa das redes e
  importa. Os números ficam no banco local, junto com os seus outros dados, e
  podem ser removidos a qualquer momento.

## Licença e teste grátis
- **Teste grátis**: o app guarda a data em que você o abriu pela primeira vez e
  a última data em que ele abriu. Esses dados ficam no cofre do Windows e na
  pasta de dados do app, servem só para contar os 15 dias e não saem do seu
  computador.
- **Chave de licença**: ela traz o nome, o e-mail e o número do pedido da
  compra. O app confere a chave no seu computador, sem internet. Ela fica no
  cofre do Windows e na pasta de dados, e não é enviada para lugar nenhum.
- **Microsoft Store**: na versão da Store, o app pergunta ao Windows se a
  licença da Store está ativa ou em teste. Essa consulta é entre o Windows e a
  Microsoft, e segue a política da Microsoft.
- **Compra direta**: a compra acontece na Hotmart, na Kiwify ou na Ticto, que
  seguem as próprias políticas. A plataforma informa ao vendedor o seu nome, o
  seu e-mail e o pedido. Com esses dados, o vendedor gera a chave e a envia
  por e-mail. Ele guarda esses dados para manter o registro das vendas e para
  reenviar a chave quando você pedir.

## Sincronização entre aparelhos (opcional)
Vem desligada. Se você ligar em **Configurações → Sincronização** e entrar com a
sua conta Google, o app copia os seus dados para uma **pasta oculta do IMUNIXX no
seu próprio Google Drive**, para que o celular e o computador fiquem iguais.
- **O que vai:** ideias, conteúdos, calendário, tarefas, séries, etiquetas,
  perfil (com a foto), metas, carrosséis, publicações, relatórios importados,
  autópsias do Desflopa, conversas do Assistente e as suas preferências (início da
  semana, ferramentas do menu, lista de desejos da Loja, avisos dispensados e os
  consentimentos que você deu). Quando os dois aparelhos mudam a mesma coisa, o app
  junta as duas versões no próprio aparelho e guarda a outra em "Diferenças"; nada
  sai para outro lugar por isso.
- **Arquivos (só se você ligar):** com **Levar também os arquivos** ligado, os
  vídeos e imagens que você usou no app (até 500 MB cada) vão para a mesma pasta
  oculta, no espaço da sua conta Google, e o outro aparelho os baixa para
  Documentos/IMUNIXX (computador) ou Download/IMUNIXX (celular). No celular isso
  só acontece no Wi-Fi. Um arquivo que você deixa de usar no app sai da pasta; as
  cópias baixadas nunca são apagadas pelo app.
- **Não vão:** os arquivos (enquanto a opção acima estiver desligada; vai só o
  nome e o caminho), os ajustes de cada aparelho (tema, notificações), a licença,
  as chaves de IA e o acesso ao TikTok.
- **Permissão pedida ao Google:** só `drive.appdata`. Com ela o app enxerga apenas
  a pasta oculta que ele mesmo criou; não consegue ler, listar nem alterar nenhum
  outro arquivo do seu Drive. O app também lê o e-mail da conta, para mostrar qual
  Drive está em uso.
- **Caminho dos dados:** direto do seu aparelho para a sua conta Google, pela API
  oficial do Google Drive. Não passa por nenhum servidor nosso e nós não temos
  acesso a essa pasta.
- **Login:** no Windows, o acesso fica guardado no cofre do sistema (Gerenciador
  de Credenciais). No Android, quem guarda a autorização é o próprio Google Play
  Services; o app não guarda token no celular.
- **Para parar:** **Desconectar** em Configurações desliga a sincronização e
  retira o acesso do app à sua conta. A cópia continua no seu Drive para os outros
  aparelhos; para apagá-la, abra o Google Drive no navegador, Configurações,
  Gerenciar apps, IMUNIXX, Excluir dados ocultos do app. Você também pode retirar
  o acesso em https://myaccount.google.com/permissions.

O uso e a transferência de informações recebidas das APIs do Google seguem a
[Política de dados do usuário dos serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy),
incluindo os requisitos de uso limitado. Os dados servem só para a
sincronização entre os seus aparelhos: não são usados para publicidade, não são
vendidos e não são lidos por pessoas.

## TikTok (opcional)
Vem desligado. No computador, em **Configurações → TikTok**, você pode conectar
a sua conta do TikTok pelo login oficial do TikTok (o app nunca vê nem guarda a
sua senha). A conexão serve para uma coisa: mandar um vídeo que você escolher,
pelo **Publisher**, para a caixa de entrada do seu TikTok como rascunho.
- **Permissões pedidas ao TikTok:** só `user.info.basic` e `video.upload`.
  - `user.info.basic`: o app lê o identificador da conta, o nome de exibição e
    a foto do perfil, para mostrar qual conta está conectada. Nada mais do seu
    perfil é lido.
  - `video.upload`: o app envia ao TikTok o arquivo de vídeo que você escolheu,
    **só quando você clica em Enviar rascunho**, e consulta se o TikTok terminou
    de processá-lo. Antes do envio, o app mostra qual arquivo vai e para qual
    conta.
- **O que o app nunca faz:** publicar em seu nome (ele não pede a permissão de
  publicar), ler os seus vídeos, comentários, mensagens, seguidores ou
  estatísticas, ou enviar algo sem você pedir. O vídeo chega como rascunho;
  legenda, música, privacidade e publicação ficam com você, no app do TikTok. A
  legenda preparada no Publisher é copiada para a sua área de transferência,
  para você colar no TikTok.
- **Onde ficam os dados do TikTok:** o acesso (os tokens) e o nome e a foto do
  perfil ficam no cofre do Windows (Gerenciador de Credenciais), nunca no banco
  do app, nos backups, nos registros ou na sincronização. O caminho é direto do
  seu computador para o TikTok, pela API oficial; não passa por nenhum servidor
  nosso e nós não recebemos esses dados. No login, o TikTok devolve um código
  temporário à página de retorno do site do IMUNIXX (no GitHub Pages), que só o
  repassa ao IMUNIXX aberto no seu computador; a página não guarda nem envia o
  código a lugar nenhum, e ele não serve sem o app.
- **Uso:** os dados do TikTok servem só para mostrar a conta conectada e enviar
  os rascunhos que você pedir. Não são usados para publicidade, não são
  vendidos, não são compartilhados com ninguém e não são lidos por pessoas.
- **Para parar:** **Desconectar**, em Configurações → TikTok, cancela o acesso
  no TikTok e apaga do computador tudo o que veio dele. Você também pode retirar
  o acesso pelo próprio TikTok, na lista de apps conectados à sua conta.
- O que você publica no TikTok segue os Termos de Serviço e a Política de
  Privacidade do TikTok.

## Outras redes sociais
O app ainda não se conecta ao YouTube nem ao Instagram (o Publisher abre a
página oficial de envio, e o Creator Analytics lê os arquivos que você importa).
Quando essas conexões existirem, serão só com o login oficial de cada serviço,
ativadas por você. Esta política será atualizada antes disso.

## Seus direitos
Você pode exportar todos os seus dados (Settings → Exportar dados) e apagá-los a qualquer
momento, desinstalando o app e removendo a pasta de dados. Os termos de uso
estão em [TERMS.md](TERMS.md) e em
https://carloshenriquemartinssena-hub.github.io/creatordoc-releases/termos.html. Não guardamos nada
sobre o que você faz no app. Se você comprou pela venda direta, o vendedor guarda
o seu nome, o seu e-mail e o número do pedido da compra. Para pedir uma cópia
desses dados ou a exclusão deles, responda ao e-mail em que a sua chave chegou.

## Contato
Dúvidas: aba **Discussions** de
https://github.com/carloshenriquemartinssena-hub/creatordoc-releases
