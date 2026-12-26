<div align="center">

# ✦ StarStatus • Archive Furrus TO

**Arquivo estelar interativo em tempo real da comunidade furry do Tocantins.**

[![Acessar céu ao vivo](https://img.shields.io/badge/ACESSAR_C%C3%89U_AO_VIVO-fb923c?style=for-the-badge&logo=googlechrome&logoColor=111)](https://rap0sinhafc.github.io/StarStatus/)
[![Firebase](https://img.shields.io/badge/Firebase-1e293b?style=for-the-badge&logo=firebase&logoColor=ffca28)](https://firebase.google.com/)
[![Realtime Database](https://img.shields.io/badge/Realtime_Database-ffca28?style=for-the-badge&logo=firebase&logoColor=111)](https://firebase.google.com/docs/database)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-f38020?style=for-the-badge&logo=cloudflareworkers&logoColor=fff)](https://workers.cloudflare.com/)

</div>

---

## 🌠 Como funciona

Cada registro adicionado transforma-se em uma estrela permanente na constelação do Tocantins, orbitando o núcleo gravitacional da sua cidade de origem. Ao clicar em uma memória, um cartão informativo abre ancorado na tela e ligado à estrela por uma corda luminosa — e, caso o rolê tenha cidade de origem e destino, a estrela ativa uma **órbita em loop (`∞`)** navegando entre os dois pontos.

Você também pode alternar para o modo **Álbum** para explorar todas as memórias em grade (com busca e filtro por cidade) ou copiar o **link direto** de qualquer estrela para compartilhar.

---

## ✨ Destaques

* **Sistemas Estelares & Órbitas em Loop (`∞`):** As memórias orbitam organizadas por cidade do Tocantins sem se misturar e traçam rotas binárias animadas quando selecionadas.
* **Modo `✦ Órbita` / `▦ Álbum`:** Alterne rapidamente entre o céu interativo e uma grade pesquisável com filtros por cidade, contagem de reações/comentários e atalhos rápidos.
* **Física & Cordinhas Orgânicas:** Arraste qualquer estrela para esticar ou romper sua ligação (com reações expressivas e partículas) ou feche o cartão para ver o fio se dissolver suavemente no céu durante 11 segundos.
* **Selo Postal & Anel de Frescor:** Cada memória exibe um carimbo retrô `CIDADE • TO` com data (crossover com o Estúdio Postal) e um anel visual que suaviza ao longo de 7 dias para destacar registros recentes — **sem apagar nada automaticamente**.
* **Álbuns, Avatar Fursona & Links Diretos:** Integração com links do **Google Fotos**, upload com compressão automática do avatar do fursona no navegador (`WebP` `240×240`, fallback `JPEG`) e compartilhamento por URL direta (`?id=...`).
* **Curiosidades & Feedback Sonoro:** Pílula *"Você sabia?"* rotativa sobre o projeto e o Cerrado tocantinense, além de acordes e efeitos cristalinos sintetizados em tempo real via *Web Audio API*.
* **Interação ao Vivo:** Barra de reações rápidas (`🐾` `🦊` `❤️` `🔥` `✨`), comentários em tempo real via Firebase Realtime Database e 24 cores de aura personalizáveis.

---

## 🕳️ Horizonte de Eventos & Segurança

Em vez de exclusão direta pelo navegador, o arquivo conta com um fluxo de moderação protegido:

* **Buraco Negro interativo:** Arraste uma estrela até o **Horizonte de Eventos** (ou clique em `🕳️ Remover` no cartão/álbum) para enviar um pedido com motivo rápido (*Pedido de remoção*, *Foto/avatar errado*, *Info incorreta* ou *Outro*) e detalhes opcionais.
* **Proxy em Cloudflare Workers:** Os pedidos são encaminhados ao Discord por um Worker usando *secret* (`DISCORD_WEBHOOK_URL`), validação de origem (CORS) e *cooldown* de 30 segundos — sem expor a URL do webhook no repositório.
* **Regras do Firebase:** Escrita pública restrita à criação de novas estrelas, reações booleanas, comentários e pedidos de remoção (sem leitura pública de `delete_requests` e sem edição/exclusão de memórias pelo cliente).

---

## 🛠️ Tecnologias

* **`HTML5 Canvas`** (céu estrelado, física orbital, curvas de Bézier, buraco negro com lente gravitacional/espaguetificação e partículas)
* **`CSS3`** (`backdrop-filter`, gaveta lateral orgânica, modo Álbum, selo postal e layout responsivo)
* **`JavaScript (ES Modules)`** + **`Web Audio API`** (pausa automática em aba oculta via `visibilitychange` e compressão de imagens client-side)
* **`Firebase Realtime Database`** (sincronização em tempo real e regras de validação)
* **`Cloudflare Workers`** (proxy seguro para moderação via Discord)
---

<p align="right">
  <sub>feito com carinho por; <strong>Guará (<a href="https://github.com/Rap0sinhaFC">@Rap0sinhaFC</a>)</strong> 🦊🌻</sub>
</p>
