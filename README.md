# Formulário de Alteração de Horários de Trabalho

Aplicação web estática para preencher, validar e imprimir o **Relatório de Alteração de Horários de Trabalho**. O sistema reúne os dados do servidor, verifica regras de jornada e prepara uma versão para impressão/PDF destinada à assinatura do servidor e da chefia imediata.

> **Importante:** esta versão funciona inteiramente no navegador. Ela não possui backend, não grava os dados em banco de dados e não envia o formulário para nenhum servidor. O PDF é obtido pela opção de impressão do próprio navegador (destino “Salvar como PDF”).

## 1. Tecnologias utilizadas

- **HTML5:** estrutura semântica do formulário e da folha de impressão.
- **CSS3:** layout responsivo, componentes visuais, estados de validação e regras específicas para impressão em papel A4.
- **JavaScript puro (Vanilla JS):** criação dos grupos e dias dinamicamente, máscaras de entrada, cálculos, validações e montagem do documento para impressão.
- **APIs nativas do navegador:** `window.print()`, eventos do DOM, `Date` e `Intl`/formatadores simples. Não há dependências externas ou processo de build.

## 2. Estrutura do projeto

```text
formulario-alteracao-horarios/
├── index.html   # Versão atualizada da aplicação
├── index_v1.html # Cópia do arquivo original, preservada para comparação/rollback
└── README.md    # Documentação do projeto, regras, testes e pendências
```

O projeto foi mantido em um único `index.html`, conforme o manual de melhorias. Isso permite publicar diretamente no GitHub Pages ou abrir o arquivo localmente em um navegador moderno.

### Organização interna do `index.html`

| Área | Responsabilidade |
|---|---|
| `<head>` | Metadados, título da página e estilos CSS. |
| Cabeçalho | Identificação do relatório e orientação inicial. |
| Cartão de regras | Apresenta os limites de descanso, trabalho contínuo e intervalo. |
| Identificação | Dados do servidor, unidade, matrícula e carga semanal contratual. |
| Tipos de alteração | Opções Definitivamente, Provisório no período, Provisório dias e Remanejamento. |
| Resumo de carga | Exibe total diário, semanal e estimativa mensal e exige confirmação. |
| Orientações e aceite | Regras do formulário e confirmação de leitura. |
| Barra fixa inferior | Estado da validação, ação de limpar e botão para gerar PDF. |
| `#sheet` | Área montada pelo JavaScript e exibida somente durante a impressão. |
| `<script>` | Máscaras, geração de campos, cálculos, validações, eventos e montagem da folha. |

## 3. Funcionalidades implementadas

### 3.1. Identificação do servidor

O formulário coleta data do relatório, SIGM (opcional), unidade, nome, cargo, matrícula e carga horária semanal contratual. Datas e horários possuem máscara de digitação. Os campos aplicáveis são validados antes da liberação da impressão.

### 3.2. Tipos de alteração

As modalidades podem ser ativadas individualmente:

- **Definitivamente:** define a data inicial e permite cadastrar um ou mais grupos de horário, cada um associado a dias da semana.
- **Provisório no período:** define data inicial e final e permite grupos de horário associados a dias da semana.
- **Provisório dias:** cadastra datas avulsas. O total trabalhado no dia deve ser igual à jornada diária habitual.
- **Remanejamento:** cadastra no mínimo dois dias para compensação de horas, comparando cada dia com a jornada habitual.

Nos grupos definitivo e período, os dias da semana são obrigatórios. O botão **Segunda a sexta** marca os dias úteis. Um dia da semana não pode ser repetido em dois grupos da mesma modalidade.

### 3.3. Jornada sem intervalo

Cada bloco de horário possui a opção **Jornada sem intervalo**. Quando selecionada, os campos de saída e retorno do intervalo são ocultados e desconsiderados, permanecendo apenas Entrada e Saída.

A jornada sem intervalo continua sujeita ao limite de até seis horas de trabalho contínuo. Uma jornada de sete horas sem intervalo deve ser bloqueada.

### 3.4. Validações de horário

O sistema analisa os horários informados e verifica:

- períodos de trabalho contínuo de, no máximo, seis horas;
- intervalo de pelo menos uma hora quando a opção sem intervalo não estiver marcada;
- descanso mínimo de onze horas entre jornadas efetivas;
- coerência da sequência de horários, inclusive quando a saída ocorre após a meia-noite;
- seleção de dias da semana e ausência de repetição entre grupos;
- correspondência entre os dias selecionados e o intervalo de datas da modalidade provisória por período.

A jornada efetiva usada na verificação do descanso considera os dias da semana selecionados nos grupos definitivo e período, além das datas avulsas informadas.

### 3.5. Carga horária e totais

A aplicação calcula:

- **Total diário:** soma dos períodos efetivamente trabalhados no grupo;
- **Total semanal:** total diário multiplicado pela quantidade de dias da semana atribuídos ao grupo;
- **Total mensal estimado:** total semanal multiplicado por cinco.

A carga semanal calculada é comparada com a carga contratual informada. Divergências bloqueiam a geração do documento. A pessoa que preenche deve marcar **Conferi os totais**. Essa confirmação é desmarcada quando os horários, os dias ou a carga contratual são alterados.

Quando definitivo e período estiverem selecionados simultaneamente, os totais semanais e mensais são apresentados separadamente para cada modalidade.

### 3.6. Provisório dias e Remanejamento

As duas modalidades têm finalidades diferentes:

| Modalidade | Regra de validação |
|---|---|
| Provisório dias | A soma do dia deve ser igual à jornada diária habitual. |
| Remanejamento | Deve haver pelo menos dois dias, todos na mesma semana (segunda a domingo), e a soma das diferenças em relação à jornada habitual deve ser zero. |

Exemplo de remanejamento válido: jornada habitual de 8 horas, um dia com 9 horas (+1h) e outro com 7 horas (-1h), dentro da mesma semana. O saldo final é zero.

### 3.7. Geração do PDF

O botão **Gerar PDF** só é habilitado quando não existem pendências. A folha de impressão é montada com os dados de identificação, modalidades selecionadas, dias da semana, horários, totais, diferenças do remanejamento, orientações e espaços para assinatura.

Para salvar:

1. Preencha os dados e corrija as pendências exibidas.
2. Marque as confirmações exigidas.
3. Clique em **Gerar PDF**.
4. Na janela de impressão do navegador, selecione **Salvar como PDF**.

## 4. Como executar localmente

1. Baixe ou clone este repositório.
2. Abra `index.html` em um navegador atualizado (Chrome, Edge ou Firefox).
3. Não é necessário instalar pacotes, configurar servidor ou executar comandos de compilação.

Para publicar com GitHub Pages, envie `index.html` e `README.md` para a branch configurada no repositório e habilite Pages nas configurações do GitHub.

## 5. Regras e premissas que precisam de validação administrativa

As seguintes regras foram aplicadas conforme o manual de melhorias recebido:

- descanso mínimo de 11 horas entre jornadas;
- trabalho contínuo limitado a seis horas;
- intervalo mínimo de uma hora quando houver intervalo;
- estimativa mensal calculada como carga semanal × 5;
- semana do remanejamento considerada de segunda-feira a domingo;
- divergência entre carga calculada e carga contratual bloqueia a geração do PDF.

Essas premissas não substituem a validação da área responsável pela jornada e pelo pagamento.

## 6. Testes previstos e roteiro de homologação

Os casos abaixo devem ser executados manualmente em navegador antes da publicação oficial. A validação de sintaxe JavaScript foi realizada, mas isso não equivale à homologação funcional em navegador ou à conferência visual de todas as páginas impressas.

| Cenário | Resultado esperado |
|---|---|
| 24/11/2026, 08:00–12:00, sem intervalo; jornada habitual de 4h | Aceitar como provisório dia. |
| 28/11/2026, 07:00–11:00, sem intervalo; jornada habitual de 4h | Aceitar como provisório dia. |
| Jornada de 7h sem intervalo | Bloquear. |
| Contrato de 40h; 07:00–12:00 e 13:00–15:00, segunda a sexta | Calcular 35h e bloquear. |
| Contrato de 40h; 07:30–12:30 e 13:30–17:00, segunda a sexta | Calcular 42h30 e bloquear. |
| Contrato de 40h; 08:00–12:00 e 13:00–17:00, segunda a sexta | Calcular 40h; liberar após confirmação dos totais e aceite. |
| Remanejamento com +1h e -1h na mesma semana | Liberar, se as demais regras forem atendidas. |
| Mesmo remanejamento em semanas diferentes | Bloquear. |
| Limpar o formulário | Apagar os dados, seleções, grupos extras e confirmações e restaurar a estrutura inicial. |

## 7. O que ainda está em aberto

Esta seção reúne decisões e verificações que precisam ser concluídas antes de considerar o sistema pronto para uso institucional.

### 7.1. Confirmações com o setor de Pagamento / área responsável

- [ ] Confirmar quais cargas horárias semanais existem e quais categorias de servidores podem utilizá-las.
- [ ] Confirmar se o cálculo mensal deve realmente utilizar a convenção semanal × 5 (por exemplo, 40h semanais = 200h mensais).
- [ ] Definir o tratamento de escalas, plantões e jornadas como 12x36, que não necessariamente fecham em uma semana fixa.
- [ ] Confirmar se uma divergência entre a carga horária informada e a calculada deve sempre bloquear o PDF ou se há exceções autorizadas.
- [ ] Validar formalmente a semana de segunda a domingo para o remanejamento.
- [ ] Esclarecer os impactos de eventuais mudanças na escala 6x1 mencionadas pela Coordenadoria.
- [ ] Validar se as regras de descanso e intervalo aplicadas são as regras administrativas corretas para todos os vínculos atendidos pelo formulário.

### 7.2. Identidade visual e documento oficial

- [ ] Substituir o identificador textual provisório do cabeçalho pelo brasão/logotipo oficial autorizado.
- [ ] Receber o arquivo de imagem correto e confirmar seu uso e posicionamento também na impressão/PDF.
- [ ] Conferir com o formulário oficial se todos os textos, campos, orientações e espaços de assinatura permanecem fiéis ao modelo institucional.
- [ ] Imprimir um exemplo com todas as modalidades selecionadas e conferir cortes, quebras de página, assinaturas e legibilidade em A4.

### 7.3. Homologação funcional

- [ ] Executar todos os casos de teste da seção 6 em Chrome e Edge; testar também Firefox, se fizer parte dos navegadores homologados.
- [ ] Testar períodos que atravessem semanas, meses e anos, inclusive datas de início/fim em dias da semana distintos.
- [ ] Testar jornadas que atravessam a meia-noite e sequências com mais de um intervalo, caso esse cenário continue sendo necessário no processo oficial.
- [ ] Testar a combinação simultânea das modalidades definitivo, período, provisório dias e remanejamento.
- [ ] Confirmar que o descanso de 11 horas é calculado corretamente em combinações de escalas e dias sem expediente.
- [ ] Verificar o comportamento em dispositivos móveis e com zoom/tamanho de fonte ampliado.
- [ ] Fazer revisão de acessibilidade: navegação por teclado, foco, rótulos, mensagens de erro e leitores de tela.

### 7.4. Publicação e governança

- [ ] Definir responsável institucional pelo conteúdo e pela aprovação das regras.
- [ ] Definir número/versão do formulário e procedimento de atualização.
- [ ] Definir se o uso continuará exclusivamente local/impressão ou se haverá, em fase futura, protocolo eletrônico ou integração com outro sistema.
- [ ] Se houver futura coleta ou transmissão de dados, realizar avaliação de segurança, privacidade, retenção e adequação à LGPD antes de implementar.

## 8. Limitações conhecidas desta versão

- Não há persistência: atualizar ou fechar a página apaga os dados preenchidos.
- Não há autenticação, banco de dados, assinatura digital, protocolo eletrônico ou envio automático.
- A geração de PDF depende do recurso de impressão do navegador.
- O total mensal é uma estimativa baseada em semana × 5 e não deve ser tratado como regra definitiva até confirmação do Pagamento.
- A identidade visual do brasão ainda precisa ser substituída pelo arquivo oficial.
- O projeto precisa de homologação funcional e conferência do PDF antes de ser utilizado oficialmente.

## 9. Histórico desta atualização

O arquivo `index_v1.html` preserva a versão recebida antes das alterações, para comparação ou retorno, conforme a preparação recomendada no manual. Esta atualização aplica as cinco frentes descritas no **Manual de melhorias do formulário de alteração de horários**: jornada sem intervalo; dias da semana nos grupos definitivo e período; cálculo e confirmação de totais; separação entre provisório dias e remanejamento; e atualização da folha de impressão para refletir as informações validadas.
