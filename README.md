# Annoying Dog Pet — Minecraft com conexão de IA

Este projeto agora inclui a integração Android e um backend Node.js para consultar a API da OpenAI com segurança.

## O que já foi preparado
- Pet pixel art flutuante e arrastável.
- Janela de conversa.
- O app envia mensagens ao backend por HTTPS.
- O backend chama a API da OpenAI.
- Personalidade de Annoying Dog e foco em Minecraft.
- A chave da API fica no servidor, não dentro do APK.

## Importante: ainda precisa configurar o servidor
Não existe uma chave de API ou hospedagem fornecida automaticamente. Por isso, a conexão real só funciona depois que você hospedar o backend e configurar sua própria chave.

### 1. Configurar o backend
É necessário um computador ou serviço de hospedagem que rode Node.js 18 ou superior.

Na pasta `backend`:
1. Instale as dependências com `npm install`.
2. Configure a variável de ambiente `OPENAI_API_KEY` com sua chave da OpenAI.
3. Opcionalmente configure `OPENAI_MODEL` (padrão: `gpt-4.1-mini`).
4. Inicie com `npm start`.
5. Publique o serviço com HTTPS e anote a URL pública, por exemplo `https://seu-dominio.example/chat`.

Não compartilhe sua chave e não a coloque no aplicativo Android.

### 2. Apontar o Android para o backend
Abra:
`app/src/main/java/com/example/annoyingdogpet/PetService.kt`

Encontre:
`private val backendUrl = "https://SEU-SERVIDOR.example/chat"`

Troque pelo endereço HTTPS real do backend que você hospedou.

### 3. Compilar e instalar
1. Abra a pasta `AnnoyingDogPet` no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Execute no Android.
4. Permita **Aparecer sobre outros apps**.
5. Toque em **Ativar / abrir o pet**.

## Limitações
- Este ZIP contém código-fonte, não um APK pronto.
- A IA não estará online até o backend ser hospedado e receber uma chave válida.
- O backend é um exemplo inicial. Antes de disponibilizar publicamente, adicione autenticação, limites de uso, proteção contra abuso e monitoramento de custos.
- O pet requer internet para as respostas da IA.
