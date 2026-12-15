# Segurança Cibernética — Simulação de Ataques de Força Bruta (DIO)

Projeto educacional de segurança cibernética que documenta, em ambiente de laboratório controlado, a simulação de ataques de força bruta com Kali Linux e Medusa contra máquinas vulneráveis propositalmente configuradas para estudo (Metasploitable 2 e DVWA).

O objetivo é entender como serviços mal configurados podem ser comprometidos e, principalmente, quais medidas de mitigação evitam esse tipo de ataque.

> ⚠️ **Uso exclusivamente educacional:** todos os testes foram realizados em máquinas virtuais próprias, em rede isolada (host-only). Nunca execute esse tipo de teste contra sistemas de terceiros sem autorização explícita. Ataques não autorizados são ilegais.

## Ambiente de laboratório

- **Máquina atacante:** Kali Linux (VirtualBox)
- **Máquinas alvo:** Metasploitable 2 e DVWA
- **Rede:** host-only, isolada da rede real
- **Ferramentas:** Medusa, Nmap e wordlists

## Etapas documentadas

1. Teste de conectividade com a máquina alvo
2. Varredura de serviços e portas com Nmap
3. Simulação de ataque de força bruta em serviço FTP com Medusa
4. Análise dos resultados e medidas de mitigação

O passo a passo completo, com comandos, prints dos testes e aprendizados, está no [relatório do projeto](relatorio-seguranca.md).

## Medidas de mitigação estudadas

- Uso de senhas fortes e únicas, evitando credenciais padrão ou fracas
- Bloqueio e limite de tentativas de login para conter ataques automatizados
- Monitoramento de logs e alertas de acessos suspeitos
- Manter serviços desnecessários desativados e sistemas atualizados

## Estrutura do repositório

```
├── README.md              # Este arquivo
├── relatorio-seguranca.md # Relatório completo dos testes e mitigação
├── 1000163683.png.jpg     # Print do teste de conectividade
├── 1000163692.png.jpg     # Print da varredura com Nmap
├── 1000163693.png.jpg     # Print da simulação com Medusa
└── imagens/               # Pasta reservada para imagens do projeto
```

## Aprendizados

- A importância de analisar os serviços expostos antes de qualquer teste
- Como credenciais fracas comprometem sistemas mal configurados
- A necessidade de políticas de segurança robustas: senhas fortes, limite de tentativas e monitoramento

## Referências

- [Medusa — ferramenta de força bruta](http://foofus.net/goons/jmk/medusa/medusa.html)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [Kali Linux](https://www.kali.org/)

## Autor

Helio — estudante de Análise e Desenvolvimento de Sistemas (ADS), em busca de oportunidades júnior em tecnologia.
