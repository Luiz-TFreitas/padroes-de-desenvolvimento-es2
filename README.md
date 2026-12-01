# Facade — A fazenda que cresceu

**Engenharia de Software II | Grupo 12 | Turno noturno**  
**Integrante:** Luiz Teodoro Sartori de Freitas  
**Categoria:** Padrões estruturais

## A história

### 1. Personagem e cenário
Antônio administra uma pequena fazenda de gado. No início, há poucos animais e funcionários, e organizar os embarques para venda é uma tarefa simples.

### 2. O problema
A fazenda cresce e os embarques passam a envolver setores especializados: manejo, pesagem, documentação, transporte e preparação do curral. Para cada embarque, Antônio precisa procurar todos os responsáveis, transmitir as informações e conhecer a ordem dos procedimentos.

### 3. A tentativa ingênua
Antônio cria uma lista de contatos e procedimentos para não esquecer nenhuma etapa. A lista ajuda, mas não resolve a dependência: ele continua precisando coordenar cada setor. Quando o horário de pesagem muda ou o transporte exige outra preparação, ele precisa revisar sua organização.

### 4. A virada
Antônio estabelece uma central de operações, conduzida por um funcionário experiente. Para organizar um embarque, passa a informar à central a quantidade de animais e a data pretendida. A central encaminha as solicitações aos responsáveis, acompanha as etapas e comunica a confirmação ou eventuais pendências.

Os setores continuam executando suas próprias atividades. O trabalho não desaparece; muda a forma de acessá-lo. Quando necessário, Antônio ainda pode consultar diretamente um setor.

### 5. A revelação
A central representa o padrão estrutural Facade (Fachada): um ponto de entrada que simplifica o uso de um subsistema complexo. A fachada encaminha as operações aos componentes responsáveis, sem substituir suas funções específicas.

### 6. A moral
Em um sistema de gestão rural, a operação de preparação do embarque pode envolver serviços de cadastro de animais, pesagem, documentação, transporte e curral. Sem a fachada, o componente cliente precisa conhecer e coordenar cada serviço. Com a fachada, ele solicita a preparação do embarque por uma operação de alto nível, e a fachada coordena os serviços envolvidos. Se a interface permanecer estável, mudanças internas podem ficar restritas à fachada e ao subsistema afetado.

O padrão é útil quando uma operação recorrente exige vários componentes e detalhes de coordenação. É desnecessário quando a interação direta já é simples, e pode atrapalhar quando uma fachada concentra responsabilidades demais.

## Relação entre a história e o padrão

| Na história | No padrão | Correspondência |
|---|---|---|
| Antônio | Cliente | Solicita a operação sem precisar conhecer todos os detalhes internos. |
| Central de operações | Facade | Encaminha as solicitações e coordena as etapas necessárias. |
| Manejo, pesagem, documentação, transporte e curral | Subsistema complexo | Componentes especializados que realizam suas próprias tarefas. |
| Solicitação de preparação do embarque | Interface simplificada | Reúne várias interações em uma operação de alto nível. |
| Listas de contatos e coordenação direta | Solução sem Facade | O cliente conhece os detalhes e depende de vários componentes. |

## Pontos fortes e fracos

| Pontos fortes | Pontos fracos |
|---|---|
| Simplifica o uso de subsistemas complexos. | Pode criar uma camada desnecessária em sistemas simples. |
| Reduz as dependências diretas do cliente em relação aos componentes internos. | Pode ocultar funcionalidades específicas necessárias a certos clientes. |
| Centraliza a coordenação de operações recorrentes, facilitando a manutenção do código cliente. | Pode se tornar um objeto deus (*God Object*) se acumular responsabilidades excessivas. |

## Fontes

- Refactoring Guru. [Facade (Fachada)](https://refactoring.guru/pt-br/design-patterns/facade). Referência técnica consultada em 01/12/2026.
- Enunciado da atividade de Engenharia de Software II: Padrões de Desenvolvimento — Storytelling.
- Imagens dos slides: ilustrações vetoriais originais produzidas especificamente para este trabalho; não foram utilizadas imagens externas.

## Apresentação

[Slides em PDF](Apresentacao_Facade.pdf)
