![](https://camo.githubusercontent.com/5fbcbe47b2d324df49a5df64f37d98604d4fab4f/68747470733a2f2f692e696d6775722e636f6d2f394f4f5439674c2e706e67)

Esta página visa traçar de forma direta e objetiva os requisitos funcionais¹ e requisitos não funcionais² do projeto
1-Requisitos Funcionais(RF): Requisitos funcionais podem ser considerados como funcionalidades que o projeto deve ter, como a possibilidade de realizar uma determinada ação.
2-Requisitos Não funcionais(RNF): Os RNF são também características que o software deve suprir, porém, diferentemente dos Funcionais, estes requisitos visam características mais "técnicas", como exemplos podemos citar a necessidade que o software possa ser utilizado em múltiplos sistemas operacionais.

# Requisitos Funcionais
1. O software deve permitir a adição de patrimônios (CRUD);
1. O software deve permitir a adição de colaboradores (CRUD);
1. O software deve prover a relação de colaboradores e patrimônios(N para N);
1. O software deve permitir a adição de categorias (CRUD);
1. O software deve permitir a adição de sub-categorias (CRUD);
1. O software deve prover a relação de um patrimônio com uma categoria;
1. O software deve prover a relação de um patrimônio com uma sub-categoria;
1. Dispor de uma dashboard com gráficos gerados a partir dos bens contidos na base de dados;
1. Disponibilizar para download as listas de patrimônios ativos(e seus respectivos responsáveis);
1. Disponibilizar para download as listas de patrimônios que desativados(bens que foi dado baixa da base de dados);
1. Ter um sistema de Admin(que pode cadastrar outros Admins) e um Super Admin;
1. Dispor de um painel de controle para um usuário Super Admin setar valores de alerta;
1. Ter um sistema de alerta caso um bem de valor superior a "x" seja baixado do sistema. (soft-delete);
1. Ter um sistema de alerta caso as baixas de bens no mês seja superior a "y";
1. Ter uma lista de e-mails para disparar relatórios; (CRUD)
1. Ter uma lista de e-mails para disparar Alertas; (CRUD - Super Admin)

# Requisitos não Funcionais
1. O sistema deve ser hospedado na Web;
1. Deve rodar em dispositivos com 8GB de Memória RAM ou mais;
1. É desejável que a interface seja amigável em dispositivos móveis(smartphones);
1. A primeira versão do software deve ser disponibilizada na língua Portuguesa(Brasil);
1. Os commits do projeto preferencialmente devem conter emojis conforme o padrão do GitMoji(https://gitmoji.carloscuesta.me/)
1. Para o desenvolvimento é preferencial que se utilize frameworks(a fim de prover maior segurança, manutenção e celeridade no desenvolvimento)