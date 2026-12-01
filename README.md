
![Versão Atual](https://img.shields.io/badge/vers%C3%A3o-1.0-brightgreen)
![Platform](https://img.shields.io/badge/plataforma-PS2-blue)
![Status](https://img.shields.io/badge/status-em%20Terminada-yellow)

Personalização
A aba Config concentra tudo que o usuário pode ajustar: idioma (português, inglês e espanhol), cinco temas de cor (azul, vermelho, verde, rosa e roxo), volume e sons de navegação, drive de instalação, partes e conexões dos downloads, desligar o console após baixar, perfil, sobre, verificação de atualizações e os créditos.
Por dentro da loja
A PStore2 é um único executável (ELF) em C, compilado com o PS2SDK. A parte gráfica usa o gsKit para falar com o Graphics Synthesizer; a interface inteira é montada com retângulos, degradê e uma fonte própria, o que deixa o programa leve e fácil de trocar de tema. A tela de abertura também é desenhada só com código, sem texturas, para não gastar memória de vídeo.
Para conversar com o mundo, ela embute os módulos de rede, USB, HD e som do PS2 (smap, ps2ip, usbd, fileXio, audsrv e companhia) dentro do próprio ELF. Por cima disso ficam o cliente HTTP/HTTPS, com TLS pelo Mbed TLS, o cliente IRC e o verificador de atualizações.
Capas rápidas
As capas dos jogos ficam no pendrive e são carregadas por uma thread de segundo plano, para a navegação nunca travar. A última rodada de otimização mudou bastante o comportamento:
• um cache na memória guarda até 24 capas já carregadas, então voltar a uma página já vista é instantâneo;
• pedidos de capas que saíram da tela são cancelados, e a fila atende primeiro o que está visível;
• a próxima página começa a carregar antes de o usuário chegar nela;
• o arquivo da capa é lido de uma vez do pendrive, e a conversão de PNG evita contas lentas para o processador do PS2;
• as capas funcionam melhor com no máximo 256 pixels no lado maior, e as ferramentas do projeto já geram nesse tamanho.
Interface renovada
A tela inicial e a de configurações ganharam um visual mais sóbrio: painéis planos, seleção na cor do tema, títulos de seção limpos, paginação no cabeçalho e textos que seguem o idioma escolhido.
Quem fez
A PStore2 é obra de duas pessoas, e cada uma cuidou de uma parte bem definida.
Pessoa
O que fez
DaviDevPS
Interface, rede, esqueleto da loja, configurações, jogos e capas dos jogos
Anthony
Interface, artes, correção de bugs
A interface foi feita pelos dois. O Davi montou a base do programa (o esqueleto da loja), a parte de rede, as configurações e o catálogo com as capas. O Anthony levantou as artes que dão identidade ao visual e foi quem caçou e corrigiu os bugs que apareciam nos testes.
O projeto também se apoia em trabalho aberto da comunidade: PS2SDK e PS2DEV, gsKit, libpng e zlib, Mbed TLS, ps2ip e netman, o PCSX2 GameIndex (lista de jogos e códigos) e o repositório xlenore/ps2-covers (capas).
Aviso legal e próximos passos
A PStore2 é um projeto independente de fãs, sem vínculo com a Sony. PlayStation e PS2 são marcas da Sony Interactive Entertainment, e as demais marcas pertencem aos seus donos. A loja é uma ferramenta: os links de download são configurados pelo usuário, e cada pessoa é responsável por usar apenas conteúdos que tem o direito de ter, como homebrews livres e cópias dos seus próprios jogos.
O que vem por aí:
• um navegador mais completo, com o plano técnico já escrito para portar o NetSurf para o PS2 (ainda não integrado);
• mais homebrews e mais capas no catálogo, com a lista crescendo a cada atualização pelo GitHub;
• mais polimento visual nas outras abas, seguindo o que foi feito na tela inicial;
• mais idiomas e mais temas, se a comunidade pedir.
Se você chegou até aqui, o recado é simples: a PStore2 existe porque o PS2 ainda merece um lugar bonito para chamar de seu.
