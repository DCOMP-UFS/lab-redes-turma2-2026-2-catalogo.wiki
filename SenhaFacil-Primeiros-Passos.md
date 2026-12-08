# 📗 Manual de Primeiros Passos: Cofre de Senhas SenhaFacil

> Parte do [Manual Executivo do SenhaFacil](./SenhaFacil).

Guia para acessar o Cofre de Senhas SenhaFacil pelo navegador ou pela extensão de navegador, a partir dos computadores do laboratório.

Os nomes de menus aparecem em inglês, com a tradução entre parênteses quando a interface estiver em português. A posição dos menus pode variar conforme a versão da interface e da extensão.

## 1. Antes de começar

Você vai precisar de:

| Item | Onde obter |
|---|---|
| Endereço do cofre | Fornecido pela equipe de TI (ver seção 2) |
| Conta (e-mail cadastrado) | Criada pela equipe de TI. O cadastro livre fica desativado |
| Senha principal | Definida por você na criação da conta |
| Navegador atualizado | Chrome, Edge ou Firefox |

### 1.1 A senha principal

A senha principal, também chamada de senha mestra, é a única senha que você precisa memorizar. Ela abre o cofre e embaralha o conteúdo no seu próprio computador, antes do envio ao servidor.

**Atenção:** a equipe de TI **não consegue recuperar nem redefinir** a senha principal. Se ela for esquecida, o conteúdo do cofre se perde.

Recomendações:

- Use uma frase longa, com pelo menos quatro palavras sem relação entre si. Exemplo de formato (não use este): `cadeira-nuvem-lápis-março`.
- Não reutilize a senha principal em nenhum outro serviço.
- Não a anote em papel deixado no laboratório nem a envie por mensagem.
- O campo de dica (*hint*) é opcional. Não escreva nele a própria senha.

## 2. Endereços de acesso

| Ambiente | Endereço | Quem acessa |
|---|---|---|
| Laboratório CT12 | A definir na implantação, com nome sob o domínio da instituição | Computadores do laboratório e rede sem fio do laboratório |
| Demonstração na nuvem | `https://100-62-160-149.sslip.io` | Qualquer computador com internet, durante as sessões de demonstração |

No CT12, o cofre só responde à rede do laboratório. Fora dela, o endereço não abre.

Confira sempre o endereço na barra do navegador antes de digitar a senha principal. O cadeado deve aparecer sem alertas.

## 3. Acesso pelo navegador

1. Abra o endereço do cofre.
2. Digite seu e-mail e clique em **Continue** (*Continuar*).
3. Digite a senha principal e clique no botão para entrar.

A lista de itens do cofre aparece em seguida.

### 3.1 Mudar o idioma para português

1. No menu lateral, abra **Settings** (*Configurações*).
2. Abra **Appearance** (*Aparência*).
3. Em **Language**, escolha **Português (Brasil)** e salve.

### 3.2 Guardar uma senha

1. Clique em **Adicionar** (*Add*) e escolha **Credencial** (*Login*).
2. Preencha:
   - **Nome do item:** como você vai reconhecer o item, por exemplo "Portal de Pesquisa".
   - **Nome de usuário:** o login do sistema.
   - **Senha:** digite a senha ou clique no ícone do gerador para criar uma senha forte.
   - **Site (URI):** o endereço do sistema. Ele permite o preenchimento automático pela extensão.
   - **Anotações:** informações adicionais, se houver.
3. Clique em **Salvar**.

### 3.3 Usar uma senha guardada

Clique no item e use os botões ao lado de cada campo para copiar o usuário ou a senha. O ícone de olho mostra a senha na tela.

### 3.4 Sair

Ao terminar, clique no ícone da sua conta e escolha **Desconectar** (*Log out*). Nos computadores compartilhados do laboratório, **sempre saia ao terminar**.

## 4. Acesso pela extensão de navegador

A extensão permite preencher usuário e senha automaticamente nos sites, sem abrir o cofre em outra aba.

O cofre é compatível com a extensão gratuita **Bitwarden Password Manager**, disponível nas lojas oficiais de extensões do Chrome, do Edge e do Firefox.

**Computadores compartilhados:** nos computadores de uso comum do laboratório, prefira o acesso pelo navegador (seção 3). Se usar a extensão, saia da conta ao terminar (seção 4.5).

### 4.1 Instalar

1. Abra a loja de extensões do navegador.
2. Procure por **Bitwarden Password Manager**. Confira se o publicador é a Bitwarden Inc.
3. Clique em **Adicionar** e confirme.
4. Fixe o ícone da extensão na barra do navegador: clique no ícone de quebra-cabeça e no alfinete ao lado da extensão.

### 4.2 Apontar para o servidor da instituição

A extensão vem configurada para o serviço comercial do fabricante. É preciso indicar o servidor do SenhaFacil **antes** do primeiro login.

1. Clique no ícone da extensão.
2. Na tela de login, localize o seletor **Logging in on** (*Entrando em*), que mostra `bitwarden.com`.
3. Escolha **self-hosted** (*auto-hospedado*).
4. Em **Server URL** (*URL do servidor*), digite o endereço do cofre (seção 2), começando por `https://`.
5. Clique em **Save** (*Salvar*).

### 4.3 Entrar

1. Digite seu e-mail e clique em **Continue**.
2. Digite a senha principal e clique em **Log in**.

Os itens guardados aparecem na extensão.

### 4.4 Preencher um site automaticamente

1. Abra o site cadastrado no item (campo **Site/URI**).
2. Clique no ícone da extensão. O item aparece em **Sugestões de preenchimento** (*Autofill suggestions*).
3. Clique no item para preencher usuário e senha.

### 4.5 Bloquear e sair

- **Bloquear** (*Lock*): fecha o cofre, mas mantém a conta conectada. Para abrir de novo, basta a senha principal.
- **Sair** (*Log out*): desconecta a conta e apaga a cópia local do cofre no computador.

Nos computadores compartilhados, use **Sair**.

As duas opções ficam em **Configurações** (*Settings*) → **Conta** (*Account security*), na extensão.

## 5. Sincronização

Uma alteração feita no navegador aparece na extensão, e vice-versa. Em geral, isso ocorre em poucos segundos. Se um item não aparecer atualizado:

1. Na extensão, abra **Configurações** (*Settings*) → **Cofre** (*Vault*) e use a opção de sincronizar o cofre (*Sync vault now*).
2. No navegador, recarregue a página (F5).

Se a equipe de TI avisar que o cofre foi **restaurado a partir de uma cópia de segurança**, saia da conta e entre de novo em todos os navegadores e extensões. Só a sincronização não basta nesse caso, porque a cópia local continua mostrando os dados anteriores à restauração.

## 6. Problemas comuns

| Situação | O que fazer |
|---|---|
| "Invalid master password" (*senha principal inválida*) | Confira o e-mail, a tecla Caps Lock e o idioma do teclado. Na extensão, confira se o servidor configurado é o da seção 2 |
| A extensão diz que a conta não existe | O servidor não foi configurado. Refaça a seção 4.2 |
| O endereço não abre | No CT12, confirme que o computador está na rede do laboratório. Na demonstração, o ambiente pode estar fora do horário das sessões |
| O navegador mostra alerta de certificado | Não continue e não digite a senha principal. Avise a equipe de TI |
| A extensão não sugere o item no site | Confira se o campo **Site/URI** do item tem o endereço do site |
| Um item apagado ou alterado continua aparecendo | Sincronize (seção 5). Se continuar, saia e entre de novo |
| Esqueci a senha principal | Não há recuperação. Procure a equipe de TI para criar uma nova conta. As senhas do cofre antigo precisarão ser cadastradas de novo |

## 7. Boas práticas

- Use o gerador para criar senhas novas, com pelo menos 16 caracteres.
- Consulte o menu **Relatórios** (*Reports*) para identificar senhas fracas ou repetidas.
- Guarde no cofre apenas credenciais de trabalho ou de estudo autorizadas pela instituição.
- No ambiente de demonstração, use somente dados fictícios.