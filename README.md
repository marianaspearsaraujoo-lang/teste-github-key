# Simulação de Keylogger e Análise de Comportamento (Ambiente Controlado)

Laboratório prático de cibersegurança para observar captura de entrada, dependência de TTY, execução em segundo plano e tráfego em loopback local. Executado apenas em ambiente próprio, com fins educacionais e defensivos.

## Etapas e Evidências (keylogger-github/)

1. *01-preparacao-ambiente.png* — Acessei o diretório do laboratório e preparei a base de trabalho para iniciar os testes.
2. *02-codigo-keylogger.png* — Estruturei o script de simulação usado para observar o comportamento da captura de entrada.
3. *03-captura-interativa.png* — Rodei o teste de forma interativa e validei a geração inicial dos logs no terminal.
4. *04-falha-terminal.png* — Tentei executar sem TTY anexado e capturei o EOFError, comprovando a quebra quando não há entrada interativa disponível.
5. *05-background-simulado.png* — Simulei um worker em segundo plano e acompanhei o bg_sim.log registrando heartbeats periódicos.
6. *06-verificacao-processo.png* — Auditei os processos após o teste para confirmar encerramento limpo, sem execução residual.
7. *07-loopback-http501.png* — Enviei requisição de teste para o servidor local em loopback e registrei o retorno HTTP 501 (método/ação não suportada no endpoint).
8. *08-conferencia-final.png* — Conferi a pasta com todos os prints numerados e prontos para versionamento.

## Resumo de Defesa
- Scripts dependentes de TTY falham fora de sessões interativas, o que já altera o padrão de execução.
- Heartbeats em log e checagem de processos ajudam a diferenciar atividade legítima de execução residual.
- Testes em loopback isolam a análise de rede sem expor serviços externos.
-
