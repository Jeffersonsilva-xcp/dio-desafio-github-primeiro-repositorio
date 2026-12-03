# Projeto: Infraestrutura Global no Microsoft Azure

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-blue)
![Tema](https://img.shields.io/badge/tema-Cloud%20Computing-0078D4)
![Plataforma](https://img.shields.io/badge/plataforma-Microsoft%20Azure-0078D4)

> Projeto de estudo desenvolvido para demonstrar os fundamentos da infraestrutura global do Microsoft Azure e como uma empresa pode utilizar regiões, zonas de disponibilidade e estratégias de recuperação de desastres.

## 1. Objetivo

Compreender como os recursos de computação em nuvem são organizados fisicamente e geograficamente e aplicar esses conceitos em um cenário empresarial fictício.

Ao final, este projeto deverá demonstrar:

- O que é um datacenter;
- O que são Zonas de Disponibilidade;
- Como funcionam as Regiões do Azure;
- Como funciona a recuperação de desastres (*Disaster Recovery – DR*);
- Como uma empresa pode utilizar essa arquitetura para aumentar a resiliência dos seus serviços.

**Tipo de projeto:** estudo de caso e documentação técnica.  
**Nível:** iniciante.  
**Plataforma estudada:** Microsoft Azure.

## 2. Cenário proposto: empresa TechSolutions

Para aplicar os conceitos, será utilizada uma empresa fictícia chamada **TechSolutions**, que vende produtos pela internet.

A empresa possui:

- Um site de vendas acessado por clientes;
- Uma aplicação responsável pelo processamento dos pedidos;
- Um banco de dados com informações de clientes e pedidos;
- Funcionários que acessam sistemas internos;
- Necessidade de reduzir interrupções e proteger os dados.

### Desafio

Como projetar uma arquitetura em nuvem que continue atendendo aos clientes caso ocorra uma falha em parte da infraestrutura? E como recuperar a operação se uma região inteira ficar indisponível?

## 3. O que é um Datacenter?

Um **datacenter** é uma instalação física preparada para hospedar equipamentos e sistemas de tecnologia da informação. Nele ficam servidores, equipamentos de rede, sistemas de armazenamento e componentes que fornecem energia, refrigeração, segurança física e monitoramento.

Os provedores de nuvem, como a Microsoft, operam datacenters para disponibilizar serviços de computação, armazenamento, redes e bancos de dados.

### Principais componentes

| Componente | Função |
|---|---|
| Servidores | Executam sistemas, aplicações e máquinas virtuais. |
| Armazenamento | Guarda arquivos, bancos de dados e cópias de segurança. |
| Equipamentos de rede | Interligam servidores e conectam os serviços. |
| Energia redundante | Ajuda a manter os equipamentos funcionando em caso de falha no fornecimento principal. |
| Refrigeração | Mantém a temperatura adequada dos equipamentos. |
| Segurança física | Controla e monitora o acesso às instalações. |

### Ilustração conceitual de um datacenter

```mermaid
flowchart TB
    DC["DATACENTER"]
    DC --> S["Servidores"]
    DC --> A["Armazenamento"]
    DC --> R["Rede"]
    DC --> E["Energia e UPS"]
    DC --> C["Refrigeração"]
    DC --> SP["Segurança física e monitoramento"]
```

### Aplicação no cenário da TechSolutions

Em vez de comprar e manter servidores físicos próprios, a TechSolutions pode contratar recursos de computação e armazenamento do Azure. A Microsoft administra a infraestrutura física subjacente, enquanto a empresa configura e protege seus recursos e dados conforme o modelo de responsabilidade compartilhada.

**Ponto importante:** contratar um serviço de nuvem não elimina as responsabilidades da empresa com identidade, permissões, dados, configurações e segurança das aplicações.

## 4. O que são Zonas de Disponibilidade?

As **Zonas de Disponibilidade** (*Availability Zones*) são localizações físicas separadas dentro de uma região do Azure. Cada zona possui infraestrutura independente de datacenter, incluindo recursos próprios de energia, refrigeração e rede.

Elas permitem distribuir recursos entre locais distintos para reduzir o impacto de uma falha localizada.

### Como funcionam?

Imagine que a aplicação da TechSolutions esteja distribuída em mais de uma zona. Se uma zona sofrer uma interrupção, os recursos implantados em outra zona poderão continuar atendendo às solicitações, desde que a arquitetura da aplicação e seus componentes tenham sido projetados para essa continuidade.

```mermaid
flowchart TB
    U["Clientes"] --> LB["Ponto de entrada / balanceamento"]
    LB --> Z1
    LB --> Z2
    LB --> Z3
    subgraph REG["Uma região do Azure"]
      subgraph Z1["Zona de Disponibilidade 1"]
        A1["Instância da aplicação"]
      end
      subgraph Z2["Zona de Disponibilidade 2"]
        A2["Instância da aplicação"]
      end
      subgraph Z3["Zona de Disponibilidade 3"]
        A3["Instância da aplicação"]
      end
    end
```

### Benefícios

- Redução de pontos únicos de falha;
- Maior disponibilidade quando os serviços oferecem suporte a zonas;
- Distribuição de aplicações e dados entre zonas;
- Maior resiliência diante de falhas localizadas.

**Atenção:** distribuir recursos entre zonas não significa que tudo será automaticamente replicado ou recuperado. É necessário escolher serviços com suporte a zonas e configurar a redundância, o balanceamento e a replicação adequadamente.

### Aplicação na TechSolutions

A empresa pode distribuir instâncias da aplicação em zonas diferentes e utilizar um serviço de balanceamento de carga compatível. Para o banco de dados, deve escolher uma opção que ofereça redundância zonal e configurar essa funcionalidade de acordo com os requisitos da aplicação.

## 5. Como funcionam as Regiões do Azure?

Uma **Região do Azure** é uma área geográfica na qual a Microsoft disponibiliza um conjunto de datacenters e serviços de nuvem. Ao criar um recurso, normalmente é necessário escolher a região onde ele será implantado, respeitando a disponibilidade daquele serviço.

A escolha da região influencia fatores como:

- Latência para usuários e sistemas;
- Disponibilidade dos serviços e recursos;
- Requisitos legais e de residência de dados;
- Continuidade de negócios e estratégia de recuperação;
- Custos, que podem variar de acordo com região e serviço.

### Organização geográfica — visão simplificada

```mermaid
flowchart TB
    G["Geografia"]
    G --> R1["Região Azure A"]
    G --> R2["Região Azure B"]
    R1 --> Z1["Zona 1"]
    R1 --> Z2["Zona 2"]
    R1 --> Z3["Zona 3"]
    R2 --> Z4["Zonas / infraestrutura disponível"]
```

### Exemplo para estudo

A TechSolutions atende principalmente clientes no Brasil. Como hipótese inicial, pode avaliar a região **Brazil South** para hospedar seus recursos de produção, considerando latência, serviços disponíveis, preço e requisitos de dados.

Uma região secundária só deve ser escolhida após avaliar os requisitos do negócio, a disponibilidade dos serviços e as regras aplicáveis aos dados. Não se deve presumir que qualquer par de regiões seja adequado para todos os sistemas.

**Importante:** regiões e zonas disponíveis, assim como os serviços oferecidos em cada uma, podem mudar. Consulte a documentação oficial antes de implantar recursos.

## 6. Como funciona a Recuperação de Desastres (Disaster Recovery – DR)?

**Recuperação de Desastres**, ou *Disaster Recovery (DR)*, é o conjunto de estratégias, processos e tecnologias utilizados para restaurar sistemas e dados após um evento grave, como uma falha extensa de infraestrutura, incidente cibernético ou indisponibilidade de uma região.

Alta disponibilidade e recuperação de desastres são conceitos relacionados, mas diferentes:

- **Alta disponibilidade (HA):** busca manter o serviço funcionando diante de falhas, geralmente com redundância dentro de uma região ou entre zonas.
- **Recuperação de desastres (DR):** prepara a recuperação do ambiente após uma interrupção de maior impacto, que pode afetar uma região inteira.

### Conceitos essenciais: RPO e RTO

| Sigla | Significado | Pergunta que responde |
|---|---|---|
| RPO | *Recovery Point Objective* | Quanto de informação, medido em tempo, a empresa aceita perder? |
| RTO | *Recovery Time Objective* | Quanto tempo a empresa aceita levar para restaurar o serviço? |

**Exemplo didático:** se a empresa definir RPO de 15 minutos, sua estratégia deverá buscar limitar a perda de dados a esse intervalo. Se definir RTO de 2 horas, deverá planejar a recuperação do serviço dentro desse prazo. Esses valores são metas hipotéticas do estudo, não garantias automáticas do Azure.

### Fluxo simplificado de recuperação

```mermaid
flowchart TD
    A["Ambiente principal em operação"] --> B["Falha grave identificada"]
    B --> C["Equipe avalia impacto e aciona o plano de DR"]
    C --> D["Verificar dados replicados e ambiente secundário"]
    D --> E["Executar failover conforme procedimento"]
    E --> F["Validar aplicação, dados e conectividade"]
    F --> G["Comunicar usuários e monitorar o serviço"]
    G --> H["Planejar failback quando seguro"]
```

### Recursos que podem apoiar a estratégia

Dependendo da arquitetura e dos sistemas utilizados, o Azure oferece recursos como:

- **Azure Site Recovery:** pode replicar máquinas virtuais compatíveis e apoiar planos de failover e failback;
- **Azure Backup:** permite criar e administrar backups de dados e cargas de trabalho compatíveis;
- **Replicação oferecida pelo serviço de banco de dados:** pode manter cópias dos dados em outra zona ou região, conforme o serviço e a configuração escolhidos.

Backup e replicação não são a mesma coisa. A replicação ajuda a manter uma cópia atualizada para continuidade, enquanto o backup permite recuperar dados de pontos anteriores. Uma estratégia robusta avalia a necessidade dos dois.

### Aplicação na TechSolutions

A TechSolutions deve documentar quais sistemas são críticos, definir RPO e RTO com as áreas de negócio, configurar backup e replicação adequados, preparar um ambiente de recuperação e testar periodicamente o plano.

Um plano de DR que nunca foi testado não deve ser considerado comprovadamente eficaz.

## 7. Como uma empresa poderia utilizar essa arquitetura?

A seguir, uma proposta conceitual para a TechSolutions. Ela serve como exercício de arquitetura; não representa uma implantação real no Azure.

```mermaid
flowchart TB
    C["Clientes e funcionários"] --> E["Entrada segura / DNS / balanceamento"]
    E --> APP

    subgraph P["Região primária — exemplo: Brazil South"]
      subgraph ZA["Zona 1"]
        APP["Aplicação - instância A"]
      end
      subgraph ZB["Zona 2"]
        APP2["Aplicação - instância B"]
      end
      subgraph ZC["Zona 3"]
        DB["Banco de dados com redundância zonal, se suportada"]
      end
      APP --> DB
      APP2 --> DB
    end

    APP --> BK["Backup e monitoramento"]
    DB --> BK
    BK --> SEC["Ambiente / região de recuperação"]
    SEC --> DR["Recursos preparados para recuperação"]
```

### Estratégia proposta

| Necessidade | Estratégia |
|---|---|
| Atender clientes | Hospedar a aplicação em recursos do Azure. |
| Reduzir falhas localizadas | Distribuir instâncias entre zonas, quando suportado. |
| Proteger informações | Configurar backup, controle de acesso e monitoramento. |
| Recuperar após desastre | Planejar replicação e recuperação em região secundária, quando apropriado. |
| Validar continuidade | Realizar testes de recuperação e registrar os resultados. |

### Etapas de implantação (planejamento)

1. **Levantamento:** identificar aplicações, dados, dependências e criticidade.
2. **Escolha da região:** avaliar latência, serviços disponíveis, custos e requisitos legais.
3. **Alta disponibilidade:** selecionar serviços compatíveis e distribuir recursos entre zonas.
4. **Proteção dos dados:** configurar backup, retenção e replicação conforme os requisitos.
5. **Recuperação de desastres:** definir região ou ambiente secundário, RPO, RTO e responsáveis.
6. **Testes:** simular falhas controladas, validar a recuperação e atualizar a documentação.

## 8. Conclusão

A infraestrutura global do Microsoft Azure permite que empresas planejem ambientes distribuídos e resilientes. Datacenters fornecem a base física; regiões organizam os recursos geograficamente; zonas de disponibilidade ajudam a reduzir o impacto de falhas localizadas; e estratégias de Disaster Recovery apoiam a recuperação diante de incidentes de maior escala.

O principal aprendizado deste projeto é que **alta disponibilidade, backup e recuperação de desastres precisam ser planejados e testados**. Apenas contratar serviços em nuvem não garante continuidade automática.

## 9. O que aprendi

- [ ] Entendi a função de um datacenter.
- [ ] Diferenciei região e zona de disponibilidade.
- [ ] Compreendi a importância da redundância.
- [ ] Diferenciei alta disponibilidade de recuperação de desastres.
- [ ] Entendi os conceitos de RPO e RTO.
- [ ] Desenhei uma arquitetura conceitual para uma empresa.
- [ ] Identifiquei pontos que precisam ser validados antes de uma implantação real.

> Atualize esta seção conforme concluir cada etapa e registre dúvidas, decisões e resultados dos seus estudos.

## 10. Referências oficiais

Consulte as páginas oficiais para validar disponibilidade regional, funcionalidades e configurações:

- [O que são regiões e zonas de disponibilidade do Azure?](https://learn.microsoft.com/pt-br/azure/reliability/availability-zones-overview)
- [Infraestrutura global do Azure](https://azure.microsoft.com/pt-br/explore/global-infrastructure/)
- [Regiões e pares de regiões do Azure](https://learn.microsoft.com/pt-br/azure/reliability/regions-paired)
- [Azure Site Recovery — documentação](https://learn.microsoft.com/pt-br/azure/site-recovery/)
- [Azure Backup — documentação](https://learn.microsoft.com/pt-br/azure/backup/)
- [Confiabilidade no Azure](https://learn.microsoft.com/pt-br/azure/reliability/)

---

**Autor:** [Seu nome]  
**Formação:** Estudos em Infraestrutura de TI, Cloud Computing e Cybersecurity  
**Plataforma de estudos:** DIO  
**Projeto:** Fundamentos da Infraestrutura Global do Microsoft Azure

> Projeto educacional. A arquitetura é ilustrativa e deve ser validada quanto a serviços disponíveis, custos, segurança, requisitos regulatórios e objetivos de continuidade antes de qualquer uso em produção.
