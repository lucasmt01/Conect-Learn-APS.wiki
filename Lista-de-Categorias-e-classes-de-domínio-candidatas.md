| LISTA DE CATEGORIAS                                | EXEMPLOS                                           |
|----------------------------------------------------|-----------------------------------------------------|
| Transações de negócio                              | Venda, Pagamento                                   |
| Transações de linhas de item                        | Cursos em vídeo, ou aula ao vivo                    |
| Produtos ou serviços relacionados com transação ou com linha de item de transação | Crédito, Pix, boletos, computador, celular, internet |
| Onde a transação é registrada                       | Servidores do sistema                               |
| Papéis de pessoas ou organizações relacionadas à transação; atores no caso de uso | Cliente, administrador de cursos, professores, sistema, empresas a procura de especialização |
| Local da transação; local do serviço                | Internet                                            |
| Eventos notáveis, cuja hora e local geralmente precisam ser lembrados | Venda, pagamento, certificação                      |
| Objetos físicos                                     | (não tem)                                           |
| Descrição de coisas                                 | Cursos, disciplinas, professores, sistema, forma de pagamento, certificação |
| Catálogos                                           | Promoções, destaques de cursos, conquistas dos clientes, patrocinadores |
| Contêiner de coisas (físico ou informacional)       | (não tem)                                           |
| Coisas em um contêiner                              | (não tem)                                           |
| Outros sistemas colaboradores                       | SistemaDeTransaçoesDePagamento                     |
| Registros de finanças, trabalho, contrato, assuntos legais | Recibo de venda, RegistroDeManutenção               |
| Instrumentos financeiros                            | Linha de Crédito, Pix, Boletos                      |
| Horários, manuais, documentos de guia de realização do trabalho | HorárioDeServiço                                  |

---

| CLASSES DE DOMÍNIO CANDIDATAS                        | ATRIBUTOS                                           |
|------------------------------------------------------|-----------------------------------------------------|
| Usuário                                              | Nome, E-mail, Senha, Tipo (aluno, professor, administrador) |
| Curso                                                | Nome, Descrição, Duração, Preço, Material Didático, Pré-requisitos |
| Disciplina                                           | Nome, Descrição, Carga Horária, Conteúdo Programático, Pré-requisitos |
| Conteúdo                                             | Tipo (Vídeo, Documento, Exercício, Avaliação), Título, Descrição, Link/Arquivo |
| Pagamento                                            | id_pagamento, data_pagamento, Método de Pagamento, Status da Assinatura, Histórico de Transações |



![MER](https://github.com/lucasmt01/Conect-Learn-APS/blob/main/MER.png)
