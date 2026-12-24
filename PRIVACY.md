# Política de privacidade do IMUNIXX

Última atualização: 24 de dezembro de 2026 (IA no celular e leitura do print no aparelho)

O IMUNIXX é um aplicativo para Windows e Android que organiza ideias,
planejamento, produção e distribuição de conteúdo. Ele foi feito para funcionar
no seu aparelho, sem conta e sem servidor nosso.

## Quais dados o app guarda
Tudo o que você escreve no app: ideias, conteúdos, roteiros, séries, revisões,
experimentos, datas, metas, sessões de trabalho, perfil de criador e
configurações. As capas que você analisa são lidas no seu computador; o app
guarda só uma prévia pequena. Esses dados ficam **somente no seu
computador**, em um banco de dados local, junto com os backups que o próprio app
faz. Não temos acesso a eles.

## O que é enviado pela internet
- **Nada sobre você ou seus conteúdos, a menos que você conecte uma IA e peça,
  ou ligue a sincronização com o seu Google Drive** (as duas são opcionais e
  vêm desligadas).
  O app não tem telemetria, anúncios, rastreamento nem análise de uso.
- A versão baixada do GitHub consulta, se você permitir, o arquivo público de
  versões no GitHub para saber se existe atualização. É um download comum: nenhum
  dado seu vai junto. A versão da Microsoft Store não faz isso; quem atualiza é a
  própria Loja.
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
- As exportações (dados e imagens de carrossel) são gravadas em
  **Download/IMUNIXX**, uma pasta que você e outros apps podem abrir.
- As conexões de IA funcionam como no computador; as chaves ficam cifradas pelo
  Android Keystore. O Ollama não aparece no celular.
- O app do celular não procura atualizações sozinho: em Settings →
  Atualizações, ele abre a página de versões no navegador.

## Publisher e Creator Analytics
- O **Publisher** prepara e confere as publicações no seu aparelho. Ao concluir,
  ele copia o texto e abre a página oficial de envio da rede no navegador; o
  envio é feito por você, na sua conta, e segue a política da rede. O app não
  publica nada em seu nome.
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
  perfil, metas, carrosséis, publicações e relatórios importados. **Não vão:** os
  arquivos de vídeo e imagem (só o nome e o caminho), os ajustes de cada aparelho,
  a licença e as chaves de IA.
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

## Redes sociais
O app ainda não se conecta às suas contas nas redes sociais (o Publisher abre a
página oficial de envio, e o Creator Analytics lê os arquivos que você importa).
Quando a conexão existir, será só com o login oficial de cada serviço, ativado
por você. Esta política será atualizada antes disso.

## Seus direitos
Você pode exportar todos os seus dados (Settings → Exportar dados) e apagá-los a qualquer
momento, desinstalando o app e removendo a pasta de dados. Não guardamos nada
sobre o que você faz no app. Se você comprou pela venda direta, o vendedor guarda
o seu nome, o seu e-mail e o número do pedido da compra. Para pedir uma cópia
desses dados ou a exclusão deles, responda ao e-mail em que a sua chave chegou.

## Contato
Dúvidas: aba **Discussions** de
https://github.com/carloshenriquemartinssena-hub/creatordoc-releases
