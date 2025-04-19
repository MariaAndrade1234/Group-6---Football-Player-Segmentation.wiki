## 📋 Backlog do Projeto – Football Dataset

| ID     | User Story | Tarefa                                                                 | Status  |
|--------|------------|------------------------------------------------------------------------|---------|
| US01   | Validar a integridade dos dados                | Criar script para verificar correspondência entre imagens e máscaras     | To Do   |
| US01   | Visualizar espectro de formatos encontrados | Criar script para verificar formatos das imagens (JPG, PNG, etc.)    | Done  |
| US01   | Validar presença de todos arquivos listados no diretório | Pegar a declaração autoral do dataset e comparar com as leituras de arquivos contidos no diretório| Done  |
| US04   | Identificar imagens corrompidas ou duplicadas | Implementar função para detectar imagens corrompidas                    | To Do   |
| US04   |                                                | Verificar duplicatas por hash/similaridade                              | To Do   |
| US04   |                                                | Remover ou marcar duplicatas                                            | To Do   |
| US07   | Verificar metadados inconsistentes             | Verificar campos ausentes em `metadata.csv`                             | To Do   |
| US07   |                                                | Validar se dimensões batem com os metadados                             | To Do   |
| US07   |                                                | Corrigir ou remover registros inconsistentes                            | To Do   |
| US03   | Visualizar distribuição de classes             | Analisar `class_distribution.json`                                      | To Do   |
| US03   |                                                | Criar gráficos de distribuição                                          | To Do   |
| US03   |                                                | Identificar classes pouco representadas                                 | To Do   |
| US02   | Treinar redes com segmentação                  | Pré-processar imagens e máscaras                                        | To Do   |
| US02   |                                                | Implementar pipeline com modelo baseline (ex: U-Net)                    | To Do   |
| US02   |                                                | Avaliar com métricas (IoU, Accuracy, etc.)                              | To Do   |
| US05   | Propor arquitetura mais leve                   | Analisar arquiteturas existentes na literatura                          | To Do   |
| US05   |                                                | Criar versão compacta (ex: MobileNet + FPN)                             | To Do   |
| US05   |                                                | Comparar desempenho e tempo de treino/teste                             | To Do   |
| US06   | Comparar métodos próprios e da literatura      | Reproduzir modelo da literatura                                         | To Do   |
| US06   |                                                | Testar modelo próprio                                                   | To Do   |
| US06   |                                                | Criar gráficos/tabelas comparativos                                     | To Do   |
| US08   | Acessar notebooks e scripts                    | Criar notebooks com validação, treino e avaliação                       | To Do   |
| US08   |                                                | Comentar notebooks com instruções passo a passo                         | To Do   |
| US08   |                                                | Publicar notebooks e scripts no GitHub                                  | To Do   |
