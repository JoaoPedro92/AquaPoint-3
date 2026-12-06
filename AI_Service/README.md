# AI_Service

Microserviço com comunicação gRPC que diz se uma imagem é um bebedouro ou não.
O modelo é uma CNN própria (entrada 128x128x3, saída sigmoid), treinada do zero com o dataset. 
Está no formato do TensorFlow.js em `src/model/bebedouro/`:
`model.json` (arquitetura) e `weights.bin` (pesos).

O formato está em `proto/bebedouro.proto`. O serviço só é acessível dentro da rede
do Docker (porta 50051); o browser nunca fala com ele diretamente.

## Correr localmente

```bash
npm install
npm start          # arranca em 0.0.0.0:50051
npm run health     # noutro terminal: verifica se o modelo está carregado
npm run classify -- caminho/foto.jpg   # classifica uma imagem
```

Variáveis de ambiente opcionais: `PORT` (50051), `AI_THRESHOLD` (0.8), `AI_MODEL_VERSION` (v3-cnn).
