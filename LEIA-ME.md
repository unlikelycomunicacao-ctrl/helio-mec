# Hélio Mec - Oficina Mecânica — Fases 1 e 2 (pasta HTML)

Arquivos HTML, CSS e JavaScript simples, sem instalar nada e sem build. O banco de dados e o login ficam no **Supabase** (PostgreSQL). A segurança é feita pelas regras do banco (RLS), por isso a *anon key* pode ficar em `js/config.js`.

## Estado

**Nada foi executado nem testado** (o ambiente onde o código foi escrito não tem internet). Siga a instalação e o checklist; se algo falhar, envie a mensagem de erro.

Inclui: login, recuperação de senha, perfis e permissões, clientes, veículos, usuários, configurações e auditoria no banco.
Fora desta fase: agenda, orçamentos, OS, estoque, financeiro, fotos, WhatsApp, PDF e relatórios.

## 1. Banco de dados (uma vez)

No Supabase → SQL Editor, cole e execute **nesta ordem** os arquivos da pasta `banco-de-dados/`:
1. `0001_base_rbac_clientes_veiculos.sql`
2. `0002_permissoes_email.sql`
3. `0003_nome_da_oficina.sql`

Depois, em Authentication → Users → Add user, crie o primeiro usuário (marque *Auto confirm*). Ele vira **Administrador**. Os demais ficam sem acesso até receberem um perfil na tela Usuários.

## 2. Configurar

Abra `js/config.js` e cole a **Project URL** e a **anon key** (Project Settings → API). Nunca use a `service_role key`.

## 3. Abrir

- **Teste local:** dê dois cliques em `index.html`. O login, clientes e veículos funcionam assim; a recuperação de senha **não** funciona abrindo o arquivo direto.
- **Uso real:** envie a pasta inteira para qualquer hospedagem estática (Netlify, Vercel, GitHub Pages, hospedagem comum). Em Authentication → URL Configuration, defina a *Site URL* e adicione o endereço de `redefinir.html` em *Redirect URLs*.

## Checklist de validação

1. Login com o administrador abre o Painel com o menu completo.
2. Segundo usuário criado no Supabase vê "Acesso ainda não liberado".
3. Em Usuários, atribua o perfil Mecânico: ele passa a ver só Painel, Clientes e Veículos, sem botões de criar.
4. Cliente com CPF inválido dá erro; com CPF válido salva.
5. O mesmo nome de novo mostra o aviso de possível duplicado.
6. Veículo com placa `abc1234` vira `ABC1234`; placa repetida dá erro.
7. Trocar o cliente de um veículo mostra os dois no histórico de responsáveis.
8. Inativar e reativar pede confirmação.
9. Em Configurações, mudar nome e cor reflete no menu após salvar.
10. No SQL Editor: `select * from audit_log order by id desc limit 10;` mostra as alterações.

## Limites desta abordagem

Sem servidor próprio, as regras de negócio ficam no banco (RLS, gatilhos e funções SQL). Isso serve bem para esta fase; para integrações com WhatsApp (que exigem segredos) serão necessárias funções de servidor (Supabase Edge Functions), nas fases futuras.


---

# Fase 2 — Ordens de serviço, orçamentos e fotos

**Nada da Fase 2 foi executado nem testado** (sem internet no ambiente de criação). Os scripts passaram só na checagem de sintaxe. Siga o checklist e envie qualquer erro.

## Como instalar a Fase 2
1. No Supabase → SQL Editor → New query, cole e execute `banco-de-dados/0004_os_orcamentos_fotos.sql`. Deve dar **Success**.
2. Substitua os arquivos da pasta pelos novos (mantenha o seu `js/config.js` já preenchido: **não** sobrescreva esse arquivo).
3. Abra o `index.html`, entre e veja o novo menu: *Ordens de serviço* e *Orçamentos*.

O 0004 também corrige a auditoria da tabela de permissões e dá aos perfis as permissões novas (ex.: o Gerente pode autorizar descontos acima do limite).

## O que a Fase 2 faz
- **OS:** número sequencial, cliente e veículo (com cópia dos dados da época), quilometragem de entrada, previsão, mecânico, reclamação, diagnóstico e observações. Status com regras no banco: transições válidas, motivo obrigatório para cancelar ou esperar peças, execução só com item aprovado, diagnóstico obrigatório antes da inspeção final, histórico de quem mudou e quando. OS encerradas não são alteradas e nada é apagado.
- **Orçamentos:** itens de serviço e peça, valores em centavos, desconto com limite configurável (acima dele só quem tem autorização salva), validade, aprovação item a item (total, parcial ou rejeitado) com canal, data, responsável e observação. Orçamento enviado não muda sem reabrir ou criar nova revisão. Dá para abrir a OS a partir de um orçamento aprovado, imprimir/salvar em PDF e copiar a mensagem para o WhatsApp (envio manual).
- **Fotos:** envio pelo celular ou computador, tipos (entrada, defeito, peça, final), legenda, galeria com links temporários, arquivo guardado em área privada. O tipo real da imagem é conferido, a foto é reduzida e a remoção é só da galeria.
- **Mecânico:** vê só as OS atribuídas a ele.

## Checklist da Fase 2
1. Em *Ordens de serviço* → **+ Nova O.S.**: escolha cliente, veículo e descreva a reclamação. Abre a tela da OS.
2. Mude para *Em diagnóstico* e tente ir direto para *Em execução*: deve **recusar**.
3. Em **Novo orçamento** (dentro da OS), adicione um serviço e uma peça, salve e **Enviar para aprovação**.
4. Tente editar um item depois de enviado: deve ser bloqueado. Use **Reabrir para edição**.
5. Registre a decisão marcando só um item: o status vira *Parcialmente aprovado* e a OS mostra autorizado e recusado.
6. Coloque a OS em *Aguardando aprovação* → *Aguardando execução* → *Em execução*: agora é permitido.
7. Em *Dados técnicos*, preencha o diagnóstico e avance para *Em inspeção final*, *Pronta para entrega* e *Concluída* (entrega). Depois disso nada mais edita.
8. Envie uma foto: ela aparece na galeria. Tente enviar um arquivo que não seja imagem: deve recusar.
9. Em Configurações, ponha limite de desconto 5%; no orçamento rascunho coloque 10%: como Administrador (autoriza) salva; com um perfil sem autorização, recusa.
10. Crie um usuário com perfil Mecânico e atribua uma OS a ele: ele só vê essa OS.
11. Painel: os cartões de OS e orçamentos mostram números reais e levam à lista.

## Limites conhecidos
- A situação *Expirado* é calculada pela data de validade na tela; não há tarefa automática que grave isso no banco.
- Fechamento financeiro, bloqueio de entrega com pagamento pendente e consumo de estoque entram com os módulos de financeiro e estoque (Fase 3).
- Envio automático de WhatsApp e geração de PDF no servidor ficam para a fase de integrações; por ora, imprimir/salvar em PDF pelo navegador e copiar a mensagem.

---

# Fase 3A — Financeiro

**Nada desta fase foi executado nem testado** (sem internet no ambiente de criação); os scripts só passaram na checagem de sintaxe.

## Instalar
1. No Supabase → SQL Editor, execute `banco-de-dados/0005_financeiro.sql` (deve dar **Success**).
2. Copie os arquivos novos para a sua pasta **sem sobrescrever o `js/config.js`**: todos os `.html`, `css/`, `js/app.js` e o novo `js/titulos.js`.
3. Abra o sistema com **Ctrl+F5**. O menu ganha *Financeiro*, *A receber* e *A pagar*.

## O que faz
- **Contas a receber:** geradas pela OS (botão *Gerar cobrança* na tela da OS, a partir da inspeção final, com o total autorizado pelo cliente, à vista ou em até 12x) ou avulsas. Não duplica a cobrança de uma OS.
- **Contas a pagar:** beneficiário, categoria, documento, vencimento e parcelamento mensal.
- **Pagamentos parciais** e várias formas (dinheiro, PIX, débito, crédito, transferência, boleto, outro). O banco recusa valor maior que o saldo e trava pagamentos simultâneos.
- **Correção sem apagar:** lançamentos errados são **estornados** (lançamento compensatório com motivo); contas são **canceladas** com motivo. Nada é excluído.
- **Situação automática:** pendente, parcial, vencida, paga, cancelada.
- **Resumo do mês** (tela *Financeiro*): por **competência** (faturamento, despesas) e por **caixa** (recebido, pago), com a definição de cada número na tela. Não chama de lucro: o custo das peças depende do módulo de estoque.
- **Entrega do veículo:** só é permitida com a cobrança gerada e paga. Em *Configurações*, a oficina pode permitir entrega com pagamento pendente; nesse caso exige perfil autorizado (Administrador e Gerente) e motivo, que fica no histórico.
- **Painel:** novos cartões (a receber, vencido, a pagar em 7 dias, recebido no mês).

## Quem acessa o financeiro
Administrador, Gerente (ver, criar e editar) e Financeiro (ver, criar, editar e estornar). Atendente e Mecânico **não** veem o financeiro. Estorno exige a permissão `finance:delete` (Administrador e Financeiro).

## Atenção: regra nova na entrega
Depois do 0005, **a OS só pode ser concluída (entregue) com a cobrança gerada e paga**. Para OS sem valor autorizado, nada muda.

## Checklist
1. Crie uma OS, aprove itens, avance até **Em inspeção final**. No cartão *Financeiro* da OS, clique em **Gerar cobrança** (teste 2x).
2. Tente **Concluída** sem receber: deve bloquear.
3. Em *A receber*, registre um recebimento parcial e depois o restante. A situação vai para *Parcial* e *Paga*.
4. Tente receber mais que o saldo: deve recusar.
5. Estorne um recebimento (com motivo): aparece o lançamento de estorno e o saldo volta.
6. Conclua a OS (entrega) depois de paga.
7. Em *A pagar*, crie uma despesa em 3x, pague uma parcela.
8. *Financeiro*: confira recebido, pago e os resultados do mês.
9. Entre com um usuário Atendente: o menu não mostra o financeiro.

## Limites conhecidos
- Sem abertura/fechamento de caixa, conciliação bancária nem anexo de comprovantes (ficam para uma próxima etapa).
- Juros e encargos existem no banco, mas ainda não há tela para lançá-los.
- A situação *vencida* usa a data no fuso configurado da oficina.

---

# Fase 3B — Estoque

**Nada desta fase foi executado nem testado** (sem internet no ambiente de criação); os scripts só passaram na checagem de sintaxe.

## Instalar
1. No Supabase → SQL Editor, execute `banco-de-dados/0006_estoque.sql` (deve dar **Success**).
2. Copie os arquivos novos para a sua pasta **sem sobrescrever o `js/config.js`**: todos os `.html` (inclui o novo `estoque.html`) e `js/app.js`.
3. Abra o sistema com **Ctrl+F5**. O menu ganha *Estoque*.

## Como funciona
- **Peças:** código (SKU) único, nome, categoria, marca, unidade, preço de venda, estoque mínimo, localização, fornecedor e situação.
- **O saldo nunca é editado à mão.** Só muda por movimentação: **entrada** (compra), **saída** (uso em OS ou saída manual), **ajuste** de inventário (quantidade contada, com motivo) e **devolução**. Cada movimentação guarda usuário, data, quantidade, motivo, origem e saldo após. Nada é apagado: erros são corrigidos por lançamento compensatório.
- **Custo médio ponderado móvel:** a cada entrada, o custo médio vira (saldo × custo médio + quantidade comprada × custo da compra) ÷ novo saldo. Saídas e ajustes saem ao custo médio do momento. Devoluções voltam ao custo da saída original.
- **Reserva é diferente de baixa:** reservar separa a peça para a OS (reduz o *disponível*, não o saldo); dar baixa registra a saída do estoque.
- **Sem saldo negativo**, salvo se a oficina ligar essa opção em *Configurações* (não recomendado). O banco trava a peça durante a operação, então dois usuários não consomem o mesmo saldo.
- **Na OS:** cartão *Peças do estoque* para adicionar peça, reservar, dar baixa, liberar e devolver. No orçamento, ao incluir uma *peça*, dá para escolher a peça do estoque; depois de aprovado, o botão **Reservar peças aprovadas** na OS faz as reservas.
- **Cancelar a OS** libera as reservas, mas é bloqueado se houver peça baixada sem devolução. **Entregar** a OS é bloqueado se restar peça reservada sem baixa.
- **Entrada com conta a pagar:** ao registrar a compra, é possível já gerar a conta a pagar (categoria *Peças e materiais*) na mesma operação.
- **Financeiro:** a tela *Financeiro* mostra o **custo das peças** do mês e o **lucro bruto estimado** (faturamento − custo das peças). Na OS, quem tem acesso ao financeiro vê a margem bruta estimada da ordem.
- **Painel:** cartão *Peças abaixo do mínimo*. Na tela de estoque: valor do estoque, itens abaixo do mínimo e as peças mais usadas em 90 dias.

## Quem acessa
Estoque: Administrador e Gerente (tudo), Atendente e Financeiro (consulta). O Mecânico não abre a tela de estoque, mas usa as peças pela OS e pelo orçamento. O custo é ocultado na tela para quem não é gestor ou financeiro.

## Checklist
1. *Estoque* → **+ Nova peça** (ex.: "Filtro de óleo", código FO-001, mínimo 2). Cadastre o mesmo código de novo: deve recusar.
2. **Entrada** de 10 unidades a R$ 20,00; depois outra de 10 a R$ 30,00. O custo médio deve ficar em R$ 25,00.
3. **Histórico**: confira as duas entradas e o saldo após cada uma.
4. **Ajustar** informando a contagem 18: cria um ajuste de −2 com motivo.
5. No **orçamento** de uma OS, adicione uma *peça* escolhendo a do estoque, envie e aprove. Na OS, clique em **Reservar peças aprovadas**: o *Reservado* sobe no estoque.
6. **Dar baixa**: o saldo cai. **Devolver**: o saldo volta.
7. Tente reservar mais que o disponível: deve recusar.
8. Tente cancelar uma OS com peça baixada: deve bloquear até devolver.
9. Em *Financeiro*, confira *Custo das peças* e *Lucro bruto estimado*.

## Limites conhecidos
- Não há inventário por contagem em lote, transferência entre locais, nem controle de lote/validade.
- O custo é ocultado na tela, mas quem tem acesso de consulta ao estoque ainda poderia lê-lo por consulta direta ao banco.
- A peça do orçamento só é ligada ao estoque se escolhida na lista; itens digitados à mão não geram reserva.
