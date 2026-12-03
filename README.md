# Entrega Fácil

Arquivos (todos na raiz): index.html, manifest.json, service-worker.js, 4 ícones PNG, firestore.rules.

## Atualizar (2 passos — sem mudar nada no Firebase desta vez)
1. (Só se ainda não fez) Firebase > Firestore > Regras: cole o conteúdo de firestore.rules e clique em Publicar. Esta versão NÃO alterou as regras. (Sem isso a Devolução é recusada pelo servidor e a nova Base de oficinas não grava nem exporta. As regras antigas foram mantidas sem alteração; só foram acrescentadas as coleções oficinas_inteligentes e oficinas_eventos.)
   **Publique as regras ANTES do index.html** — até lá o app funciona normalmente e guarda a base pendente no aparelho para enviar depois.
2. GitHub: envie index.html e service-worker.js para a raiz do repositório, substituindo os atuais.
3. Abra o app com internet, feche e abra de novo (para o celular pegar a versão nova).

## Botão voltar do celular
Fecha a janela aberta, volta pelas telas visitadas (no painel admin sobe um nível) e, na página principal, pergunta "Deseja sair do aplicativo?". Ao confirmar, toque em voltar mais uma vez (o navegador não permite que o site se feche sozinho).

## Tipos de registro
Entrega Padrão (azul), Coleta (rosa/vermelho), Devolução (roxo), Entrega Especial (âmbar, retroativa).
Devolução: foto do produto devolvido, vendedor (obrigatório), motivo/descrição (opcional), data/hora/localização automáticas.

## Modo offline
Sem internet o registro fica guardado no aparelho e é enviado sozinho quando a conexão volta.

## Navegação entre apps
O ícone "Rotas" (centro da barra) abre o Equipeças Rotas na mesma aba. No Equipeças Rotas, o ícone "Entregas" volta para cá. Os apps seguem independentes.

## Base inteligente de oficinas (novo)
Cada entrega/coleta/devolução salva com nome de estabelecimento e GPS válidos alimenta, em segundo plano, a coleção `oficinas_inteligentes` (sem duplicar). Painel: Ajustes > Administrador > "Abrir base de oficinas" (consulta, busca, exportar JSON e CSV).
Para a base reconhecer o estabelecimento, o funcionário precisa digitar o NOME DO ESTABELECIMENTO no campo "Nome da entrega" (nomes automáticos como "Entrega 3" são ignorados).

## Visual moderno e ditado por voz
- Novo visual: cabeçalho translúcido, barra inferior flutuante com ícones, cartões com cor por tipo, janelas que deslizam de baixo, tela de login com destaque azul e animações leves (respeita a opção "reduzir movimento" do celular).
- Microfone nos campos de texto (nome da entrega/coleta/devolução, vendedor, motivo/observações e busca do Histórico). Toque no microfone e fale; toque de novo para parar.
- Ao começar a falar, o nome automático ("Entrega 2") é substituído pelo que foi dito. Se a pessoa já tinha digitado algo, a fala é acrescentada ao final.
- Requisitos: Chrome/Edge (Android ou computador), internet e permissão do microfone. Onde o navegador não oferece ditado (ex.: Safari instalado na tela inicial do iPhone) o botão avisa para usar o microfone do teclado do celular.
- Extras: botão "Hoje" no calendário, resumo do dia por tipo, perfil com inicial em Ajustes, botão "Instalar aplicativo" (quando o navegador permite) e vibração curta ao salvar.


## Ponto inteligente (versão 10) — LEIA ANTES DE ATUALIZAR
**Ordem obrigatória:** 1) Firebase > Firestore > Regras: cole o `firestore.rules` **inteiro** e clique em **Publicar** (as regras do ponto mudaram; sem isso o ponto novo é recusado). 2) Envie `index.html` e `service-worker.js` ao GitHub. 3) Abra o app com internet e feche/abra de novo.
Nenhuma coleção foi apagada ou recriada, nenhum dado antigo foi alterado. Só há UMA coleção nova: `ponto_log` (auditoria do administrador), criada sozinha no primeiro uso.

**Funcionário (3 botões):** Registrar entrada (exige GPS dentro do raio da loja) · Registrar volta do almoço (GPS gravado, de qualquer lugar; a saída para almoço é CALCULADA = volta − 1h15) · Registrar saída extraordinária (a partir das 18:00, GPS gravado, horário real). A saída normal das 18:00 é consolidada automaticamente, sem botão.
**Marcas:** M = manual · A = automático (calculado) · C = corrigido/lançado pelo administrador.
**Consolidação das 18:00:** é calculada a partir dos registros (nunca depende do celular aberto nem de agendador): dia encerrado e sem saída extraordinária válida até 19:30 = saída 18:00 (A). Calcular várias vezes dá sempre o mesmo resultado, não cria documentos e não duplica. Saída extraordinária depois de 19:30 NÃO substitui as 18:00: vai para a fila "Saídas fora do prazo para revisar" do administrador (Aceitar / Manter).
**Administrador > Controle de ponto:** Configuração da jornada (18:00, 17:30, 19:30, almoço 75 min, raio, coordenadas/endereço/nome da loja) · Relatório mensal em PDF (funcionário + mês + ano) · Auditoria de localização (GPS, precisão, distância, endereço aproximado, Google Maps, CSV) · Calendário/correções (toda alteração exige justificativa e guarda original, responsável e data; nada é apagado: "anular" mantém o registro no histórico) · Revisões · Resumo com horas, extras e faltas por funcionário · CSV com os novos campos.
**Mudar a configuração** só vale para as jornadas futuras: cada dia guarda os parâmetros com que foi iniciado.
**Dias antigos** (anteriores a esta versão) continuam como estavam: não recebem horários automáticos inventados.
**Sábado:** continua só com a entrada (sem saída automática, pois não há horário definido).

## Ponto eletrônico (NOVO)
**Ordem para atualizar:** 1) Firebase > Firestore > Regras: cole o `firestore.rules` e **Publique**. 2) Envie `index.html` e `service-worker.js` ao GitHub. 3) Abra o app com internet e feche/abra de novo.
(O ponto usa coleções novas: `pontos`, `ponto_just` e `ponto_config`. As regras antigas não mudaram.)

**Funcionário:** botão verde "Ponto" no topo (bolinha laranja = falta registrar). Um toque em "Registrar entrada/volta do almoço": o app lê o GPS e, se estiver na loja, grava na hora, sem digitar nada.
- Até 10:30 = Entrada; depois = Volta do almoço. Sábado: só Entrada.
- Entrada até 09:20 = verde. Depois disso o app pede justificativa e o dia fica amarelo.
- Sem internet: grava com a hora do celular e envia sozinho depois (marcado "feito sem internet").
- Se o GPS não responder, aparece "Registrar sem localização" (exige justificativa; dia amarelo).
- Calendário: verde (em dia), amarelo (justificado), vermelho (pendente), branco (domingo/feriado/folga aprovada). Dia de hoje fica "em andamento" e só vira vermelho depois que passa.
- "Justificar / pedir folga": esqueci de bater, problema no GPS, etc. A folga fica vermelha até o admin aprovar; aprovada, fica branca.

**Administrador** (Ajustes > Administrador > Controle de ponto): defina a **data de início** (dias antes não contam como falta), aprove/recuse folgas, veja "Hoje", o relatório do mês por funcionário (verdes/amarelos/vermelhos/atrasos), baixe CSV, cadastre feriados e abra o calendário de cada pessoa para lançar/editar/remover ponto e abonar. Ajustes do admin ficam marcados "lançado pelo administrador".

**Ajustes rápidos** (bloco `PT` no início da seção "8C" do index.html): coordenadas da loja, raio (300 m), limite do verde (09:20), corte do almoço (10:30).
