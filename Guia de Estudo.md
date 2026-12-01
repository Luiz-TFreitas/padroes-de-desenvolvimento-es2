# Guia de estudo — Facade

Material de preparação. Não utilizar como roteiro de leitura durante a apresentação.

**Tempo-alvo:** 8 minutos e 30 segundos. Cronometre uma apresentação completa em voz alta; os tempos são estimativas.

| Slide | Tempo | Ideias que você precisa saber explicar |
|---|---:|---|
| Fazenda | 45 s | Antônio; pequena fazenda; poucos funcionários; embarque simples. |
| Crescimento | 45 s | Mais animais, funcionários, embarques e especialização. O crescimento não é ruim, mas traz complexidade. |
| Complexidade | 1 min | Percorra os cinco ícones e explique as etapas: separar animais, pesar, preparar documentos, organizar transporte e curral. Antônio coordena todos os responsáveis. |
| Sobrecarga | 1 min | Lista de contatos e horários; por que a lista não elimina as dependências; exemplo de mudança no horário da pesagem e necessidade de reorganizar a preparação. |
| Organização | 1 min | Central com funcionário experiente. Uma solicitação informa quantidade e data. A central conhece o procedimento. |
| Simplicidade | 1 min | Acompanhe as setas: uma solicitação chega à central, que encaminha as etapas aos setores. A complexidade continua; os setores mantêm suas responsabilidades e podem ser consultados diretamente. |
| Facade | 1 min 30 s | Revelação: padrão estrutural. Compare os dois diagramas e associe Antônio ao cliente, central à fachada e setores ao subsistema. Explique interface simplificada e redução de acoplamento. |
| Equilíbrio | 1 min 30 s | Aplicação no sistema rural: uma operação de embarque coordena serviços. Vantagens: simplicidade, menos dependências, manutenção. Limites: funcionalidades específicas, camada desnecessária e risco de objeto deus. |
| Créditos | 10 s | Identificação e agradecimento. |

## Perguntas que podem aparecer

**O que é Facade?** Um padrão estrutural que oferece uma interface simplificada para um subsistema complexo.

**Ele elimina a complexidade?** Não. A coordenação é encapsulada pela fachada, e os componentes internos continuam existindo.

**A fachada faz o trabalho de todos os setores?** Não. Ela encaminha e coordena as operações. Cada componente executa sua própria responsabilidade.

**Por que é estrutural?** Porque organiza a forma como o cliente se relaciona com um conjunto de componentes existentes.

**O que é acoplamento?** O grau de dependência entre componentes. Sem a fachada, o cliente depende diretamente de vários serviços; com ela, a interface de alto nível pode reduzir essas dependências.

**Precisa existir uma única fachada no sistema?** Não. Podem existir fachadas distintas para operações ou subsistemas diferentes.

**O acesso direto ao subsistema é proibido?** Não pelo padrão. A fachada oferece uma forma mais conveniente de acesso; necessidades específicas podem justificar acesso direto, dependendo da arquitetura.

**Quando não utilizar?** Quando a interação direta já é simples ou quando o cliente precisa de funcionalidades específicas que a fachada não expõe.

**Qual o maior risco?** A fachada acumular responsabilidades que pertencem aos serviços internos e virar um objeto deus.

**Qual a diferença entre Facade e Mediator?** Facade simplifica o acesso do cliente ao subsistema; Mediator centraliza a comunicação entre componentes. No Facade, os componentes internos podem continuar comunicando-se diretamente.

**Qual a diferença entre Facade e Adapter?** Adapter compatibiliza interfaces que não se encaixam; Facade oferece uma interface mais simples para um subsistema existente.

Fonte técnica: https://refactoring.guru/pt-br/design-patterns/facade
