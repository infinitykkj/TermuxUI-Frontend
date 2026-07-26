# Termux Custom App Frontend

Este projeto é um fork do **Termux** transformado em uma interface (frontend) para criar aplicativos Android baseados em ferramentas de linha de comando. 

A ideia central é que você não precise mexer no código Java/Android complexo para criar sua própria ferramenta. Basta configurar seus comandos em um arquivo XML, trocar o ícone e compilar.

---

## 🚀 Como Customizar seu App

### 1. Nome e Título (XML)
O nome do aplicativo (que aparece no launcher) e o título da interface principal são configurados diretamente no arquivo:
`app/src/main/res/xml/normal_ui_commands.xml`

Abra o arquivo e edite os atributos da tag raiz `<commands>`:
```xml
<commands
    app_name="Nome do Seu App"
    ui_title="Título da Interface">
    ...
</commands>
```
> [!IMPORTANT]
> O `app_name` é aplicado durante a build. Alterar este valor requer uma recompilação completa para mudar o nome no ícone do celular.

### 2. Ícone do Aplicativo
Para mudar o ícone do seu app, basta substituir a imagem:
`app/ic_launcher_source.png`

O sistema de build irá gerar automaticamente todas as variações de tamanho e ícones adaptativos (round, adaptive, etc) a partir desta imagem PNG de alta resolução.

---

## 🛠️ Gerenciando Comandos (O arquivo XML)

O coração do app é o arquivo `app/src/main/res/xml/normal_ui_commands.xml`. Nele você define os botões e como eles interagem com o usuário.

### Estrutura Básica
```xml
<command
    label="Texto do Botão"
    command="comando --argumentos" />
```

### Funcionalidades Dinâmicas (Placeholders)
Você pode solicitar informações ao usuário antes de executar um comando usando a sintaxe `[hint=Dica:type=TIPO]`.

#### 📝 Campo de Texto (`type=text`)
Abre um popup para o usuário digitar um texto.
```xml
<command
    label="Instalar Pacote"
    command="apt install [hint=Nome do pacote:type=text] -y" />
```

#### 📄 Selecionador de Arquivo (`type=get_file_path`)
Abre o seletor de arquivos nativo do Android e retorna o caminho completo do arquivo escolhido.
```xml
<command
    label="Ver Arquivo"
    command="cat [hint=Escolha o arquivo:type=get_file_path]" />
```

#### 📁 Selecionador de Diretório (`type=get_dir_path`)
Abre o seletor de pastas e retorna o caminho da pasta selecionada.
```xml
<command
    label="Listar Pasta"
    command="ls -la [hint=Escolha a pasta:type=get_dir_path]" />
```

---

## 🏗️ Como Compilar

1. Certifique-se de ter o **Android Studio** instalado.
2. Clone este repositório.
3. Edite o `normal_ui_commands.xml` e troque o `ic_launcher_source.png`.
4. No Android Studio, vá em **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK gerado estará em `app/build/outputs/apk/debug/`.

---

## 🛡️ Características deste Fork
- **Interface Normal por Padrão**: O app inicia em uma interface simplificada com botões grandes, ideal para usuários finais.
- **Terminal em background**: O terminal do Termux continua rodando por trás, mas o usuário interage apenas com os botões e popups.
- **Gerenciamento de Permissões**: Corrigido para solicitar permissão de armazenamento apenas se necessário, garantindo uma inicialização limpa.

---
*Baseado no projeto original [Termux](https://github.com/termux/termux-app).*