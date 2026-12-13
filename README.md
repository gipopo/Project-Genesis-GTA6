[README.md](https://github.com/user-attachments/files/36288820/README.md)
<div align="center">

# 🔴 PROJECT GENESIS — GTA VI

### V2.0.0 FINAL EDITION

**Desenvolvido por John (Loki) 🇧🇷**

![Versão](https://img.shields.io/badge/Vers%C3%A3o-2.0.0-ED1635?style=for-the-badge)
![Linguagem](https://img.shields.io/badge/C%2B%2B-C%2B%2B17-444444?style=for-the-badge)
![SDK](https://img.shields.io/badge/ViceHook-0.6.1-444444?style=for-the-badge)
![Modo](https://img.shields.io/badge/Modo-Hist%C3%B3ria%20Offline-ED1635?style=for-the-badge)

**Seu jogo. Sua experiência. Suas possibilidades.**

</div>

---

## 🚀 Uma nova etapa do Genesis

O PROJECT GENESIS nasceu da minha vontade de explorar o potencial do GTA VI e construir algo próprio para a comunidade de modding. O que começou como um menu simples evoluiu para um projeto independente em C++, com interface personalizada, recursos de exploração e ferramentas de controle do modo história.

A versão **2.0.0 Final Edition** representa o encerramento deste ciclo de desenvolvimento. Depois de várias atualizações, concentrei os esforços em revisar o código, corrigir comportamentos inconsistentes e reduzir o trabalho desnecessário durante o jogo, preservando os recursos das versões anteriores.

Mais do que adicionar opções, a prioridade desta versão foi oferecer uma base mais organizada, leve e estável.

## 📦 O Genesis em números

| Recurso | V2.0.0 |
| :--- | ---: |
| Abas do menu | 10 |
| Entradas do menu | 67 |
| Modelos-base no catálogo de veículos | 327 |
| Categorias de veículos | 15 |
| Limite configurável de NPCs no WALL | 50 |
| Arquivos de testes aprovados em ambiente simulado | 15 |
| Texturas originais preservadas | 22 |

## ⚡ Novidades da atualização 2.0

- Interface estática e modo leve permanente, sem animações desnecessárias.
- Organização e alinhamento das dez abas.
- Projeção do WALL atualizada a cada frame para acompanhar os movimentos da câmera.
- Telemetria dos NPCs distribuída em lotes de até oito por frame quando o limite é superior a 16.
- Cache de índices dos ossos, posições e cálculos gráficos do FOV.
- Fila de comandos protegida e processada na rotina do jogo.
- Prioridade para o reset de emergência pelo F7.
- Melhor tratamento de transições, trocas de personagem e de veículo.
- Controle de solicitações de dinheiro, armas e spawn para evitar duplicações acidentais.
- Compilação otimizada e instalador com backup, verificação de integridade e rollback em caso de falha.

## 🎮 Funcionalidades

| Aba | Recursos |
| :--- | :--- |
| **Jogador** | Invencibilidade, vida, colete, estamina, controle de procurado e Modo Anjo para a reputação dos protagonistas. |
| **Dinheiro** | Solicitações de dinheiro em parcelas com confirmação de saldo. |
| **Armas** | Entrega de armas, munição infinita e ajuste experimental de recuo visual. |
| **Aimbot / NPCs** | Assistência experimental de mira para NPCs, seleção de cabeça ou peito, FOV, suavidade, distância e diagnóstico. |
| **Veículos** | Reparo, proteção, velocidade, desbloqueio, opções de acesso e catálogo para spawn. |
| **Mundo** | Controle de clima, horário, teleporte, favoritos, densidade e NoClip. |
| **Configurações** | Navegação, controles e reset dos recursos. |
| **Habilidades** | Bônus temporários de vida, cardio e foco. |
| **Velocímetro** | HUD personalizado com velocidade, combustível e estado do nitro quando disponível. |
| **WALL** | Visualização dos NPCs com caixas, linhas, distância, vida, colete, esqueleto e informações de armas. |

### 🚗 Catálogo de veículos

São 327 modelos-base da build de referência, distribuídos em 15 categorias, incluindo superesportivos, clássicos, motos, utilitários, embarcações e aeronaves. Escolha a categoria, selecione o modelo e confirme o spawn. O catálogo não inclui todos os kits e variantes especiais; alguns modelos exigem condições específicas para criação.

### ⛈️ Controle climático

Selecione o clima que deseja e mantenha-o durante a sessão, sem temporizador de expiração. O Genesis utiliza o bloqueio climático e verifica alterações feitas pelo jogo, reaplicando a seleção quando necessário. A opção AUTO devolve o controle ao ciclo natural. Recomendo retornar ao AUTO antes de iniciar missões roteirizadas.

### 👁️ WALL / ESP

Todas as opções visuais são independentes. O limite de NPCs pode ser ajustado entre 4, 8, 12, 16, 24, 32, 40 e 50, com até seis esqueletos simultâneos. O padrão inicial é de oito NPCs para priorizar o desempenho. O resultado depende das entidades carregadas pelo jogo; a leitura de colete, esqueleto e armas continua experimental, e não representa necessariamente todo o inventário de um NPC.

## 🛠️ Requisitos e instalação

- Windows de 64 bits.
- Ambiente de GTA VI compatível com a build de referência 1.0.2.1.
- ViceHook SDK 0.6.1 e ViceHook instalado corretamente no ambiente do jogo.
- Visual Studio ou Build Tools com ferramentas de desenvolvimento C++ (MSVC x64).
- PowerShell.

Baixe o pacote `PROJECT_GENESIS_V2.0.0_FINAL_SOURCE.zip` na seção **Releases** deste repositório. O pacote contém o código-fonte, não um ASI pré-compilado.

### Atualização de uma instalação existente

1. Feche o jogo e os launchers.
2. Extraia o ZIP e abra o PowerShell na pasta `project_genesis_v200`.
3. Confira se o jogo utiliza o caminho esperado pelo instalador: `%USERPROFILE%\Downloads\vodka-win64\mods`. Caso contrário, ajuste a variável `$Mods` em `INSTALL_UPDATE.ps1` para a sua instalação.
4. Execute:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\INSTALL_UPDATE.ps1
```

O instalador compila o ASI, verifica a versão e cria um backup antes da substituição. Ele atualiza apenas `ProjectJL.asi`, preservando o ViceHook e as texturas já instaladas.

### Primeira instalação

Com o ViceHook 0.6.1 já instalado e o jogo fechado, execute `BUILD_PROJECT_JL.ps1` na pasta extraída. Copie o arquivo `dist\ProjectJL.asi` e a pasta `dist\GenesisHUD` para a pasta `mods` do jogo. Não substitua indiscriminadamente arquivos do port ou o ViceHook de uma versão incompatível. Consulte o `README.txt` incluído no pacote para detalhes técnicos.

## ⌨️ Controles

| Tecla | Ação |
| :--- | :--- |
| F6 | Abrir ou fechar o menu |
| Setas | Navegar e alterar opções |
| Enter | Confirmar |
| Esc / Backspace | Voltar |
| Page Up / Page Down | Avançar ou retroceder dez modelos no catálogo |
| F7 | Reset de emergência dos recursos ativos |

A navegação por controle depende do reconhecimento dos eventos pelo ViceHook. O F7 não desfaz dinheiro, armas, veículos criados ou reputação já alterada.

## 🔍 Auditoria e transparência

A entrega 2.0 inclui `AUDITORIA_V2.0.0.txt`, `TEST_RESULTS.txt` e a suíte de testes. Os 15 arquivos de testes passaram em ambiente Linux, com C++17 e integrações simuladas. A compilação completa no MSVC e a validação desta versão final no jogo ainda precisam ser realizadas. Não há promessa de ausência de erros ou de ganho específico de FPS.

Para relatar um problema, abra uma **Issue** com a build utilizada, a versão do Genesis, os passos para reproduzir e o trecho relevante de `ViceHook.log` (sem informações pessoais).

## 👨‍💻 Sobre o desenvolvedor

Sou John, conhecido como Loki, desenvolvedor brasileiro independente com experiência na comunidade FiveM, Creative/vRP, QBCore, interfaces e sistemas personalizados. O Genesis é uma extensão dessa trajetória e da minha curiosidade sobre desenvolvimento de jogos e modding.

Obrigado a todos que acompanham o projeto, testam as versões e compartilham sugestões. Cada contribuição ajuda o Genesis a evoluir.

## 🤝 Créditos e referências

- [ViceHook — Ethan Aldrich / 0x000NULL](https://github.com/0x000NULL/vicehook): SDK e referências técnicas.
- [Kerosene — ACDevkit e colaboradores](https://github.com/ACDevkit/Kerosene): pesquisas comunitárias e catálogo de modelos de veículos.
- [HexM](https://hexm.net/gta6-bones/): referência de ossos dos personagens.
- Autores e colaboradores das pesquisas de modding referenciadas nos arquivos de documentação do projeto.

Os avisos de licença e atribuições de terceiros estão incluídos no pacote. GTA VI pertence aos seus respectivos titulares; o Genesis é um projeto independente, sem vínculo oficial com a Rockstar Games ou a Take-Two Interactive.

## ⚠️ Aviso de utilização

Desenvolvido exclusivamente para o modo história offline. Não oferece suporte ao multiplayer. Utilize apenas em um ambiente de jogo obtido legalmente e compatível. Faça backup dos seus saves, teste primeiro em um slot separado e utilize o F7 antes de sair ou recarregar o jogo. Algumas alterações podem afetar o progresso salvo.

---

<div align="center">

**PROJECT GENESIS — V2.0.0 FINAL EDITION**

Desenvolvimento independente brasileiro 🇧🇷 · John (Loki)

⭐ Se gostou do projeto, deixe uma estrela no repositório!

</div>
