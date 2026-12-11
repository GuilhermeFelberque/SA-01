# Sistema de Gestão de Chamados – Equipe 3

Help desk com fluxo **N1 → N2 → N3**, matriz de prioridade, SLA, histórico de tramitações,
base de conhecimento, suporte remoto e dashboard.
Spring Boot 3 · Spring Data JPA · Spring Security · Thymeleaf + Bootstrap 5 · MySQL.

📄 Documento técnico (GLPI x sistema próprio, fluxograma, tabela dos 10 chamados, respostas): [`docs/DOCUMENTACAO.md`](docs/DOCUMENTACAO.md)

## Requisitos
- Java 17+
- Maven 3.8+ (ou a IDE: IntelliJ / Eclipse / VS Code)
- MySQL 8 rodando em `localhost:3306`

## Como executar (Windows / PowerShell)

1. Abra o MySQL e confirme que o serviço está iniciado.
2. Abra o PowerShell dentro da pasta `sistema-chamados`.
3. Na primeira execução, carregue o esquema e os dados fictícios **uma única vez**:

```powershell
$env:DB_USER="root"
$env:DB_PASSWORD="SUA_SENHA_DO_MYSQL"
$env:DB_INIT="always"
mvn spring-boot:run
```

4. Depois que o sistema iniciar, acesse **http://localhost:8080**. Pare a aplicação com `Ctrl+C` e, nas próximas inicializações, use:

```powershell
$env:DB_INIT="never"
mvn spring-boot:run
```

> Importante: `DB_INIT=always` executa scripts que apagam e recriam as tabelas. Use somente na primeira instalação ou quando quiser restaurar os dados fictícios. Nunca use essa opção se quiser preservar chamados cadastrados.

As contas de demonstração possuem senhas individuais:

| Perfil | Login | Senha de demonstração |
|---|---|---|
| Supervisor | `supervisor@softhouse.com` | `Supervisora#2026` |
| Técnico N1 | `ana.n1@softhouse.com` | `AnaN1#2026` |
| Técnico N1 | `bruno.n1@softhouse.com` | `BrunoN1#2026` |
| Técnico N2 | `carla.n2@softhouse.com` | `CarlaN2#2026` |
| Técnico N2 | `gustavo.n2@softhouse.com` | `GustavoN2#2026` |
| Técnico N3 | `daniel.n3@softhouse.com` | `DanielN3#2026` |
| Técnico N3 | `eduardo.n3@softhouse.com` | `EduardoN3#2026` |
| Solicitantes | `joao@alfavarejo.com.br`, `maria@alfavarejo.com.br`, `pedro@betalogistica.com.br`, `juliana@betalogistica.com.br`, `lucas@gamasaude.com.br`, `patricia@gamasaude.com.br`, `rafael@deltaeducacao.com.br`, `camila@deltaeducacao.com.br`, `thiago@epsilonfinanceira.com.br` | `Joao#2026A`, `Maria#2026B`, `Pedro#2026C`, `Juliana#2026D`, `Lucas#2026E`, `Patricia#2026F`, `Rafael#2026G`, `Camila#2026H`, `Thiago#2026I` (na mesma ordem) |

### Banco de dados
- O banco `chamados_db` é criado automaticamente (`createDatabaseIfNotExist=true`). O usuário MySQL padrão é `root` e a senha padrão é vazia; ajuste `DB_PASSWORD` se seu MySQL tiver senha.
- O modo padrão é `DB_INIT=never`, para impedir que as tabelas sejam apagadas quando o sistema reiniciar.
- Na primeira instalação, defina `DB_INIT=always` apenas uma vez: o script `schema.sql` recria as tabelas e `data.sql` insere a massa de demonstração. **Isso apaga dados anteriores.**
- Alternativamente, crie/preencha o banco manualmente: `mysql -u root -p chamados_db < sql/01_schema.sql` e depois `mysql -u root -p chamados_db < sql/02_data.sql`.

### Gerar o .jar
```bash
mvn clean package
java -jar target/sistema-chamados-1.0.0.jar
```

## Roteiro rápido de demonstração
1. **Solicitante** `joao@alfavarejo.com.br` → *Abrir chamado* → ao escolher tipo, impacto e urgência aparece o **resultado do cálculo** (pontos, prioridade, SLA e nível responsável). Ex.: Bug Crítico x Crítica = 8 pontos → N2.
2. **Técnico N1** `ana.n1@…` → *Minha fila* → assumir → *Escalonar* para N2 com justificativa.
3. **Técnico N2** `carla.n2@…` → assumir → escalar para N3. (O N2 e o N3 também podem **assumir direto** chamados de níveis abaixo: em *Minha fila* use as abas N1/N2.)
4. **Técnico N3** `daniel.n3@…` → assumir → registrar solução (o campo *Release/Commit/Hotfix* é obrigatório).
5. **Solicitante** → aprova ou reprova a solução → chamado **Fechado**. Todo o caminho aparece no histórico.
6. Suporte remoto: técnico *Solicitar acesso* → o solicitante vê um aviso no topo do chamado e clica em **Aceitar** ou **Recusar** → se aceitar, o técnico registra o diagnóstico.
7. **Supervisor** → *Dashboard*. Chamados de referência: #9 (N1→N2→N3), #6 (crítico com hotfix), #8 (remoto).

## Saída automática por inatividade
Depois de **20 segundos** sem mexer no site (mouse, teclado, rolagem ou toque), o usuário sai da conta automaticamente.
O contador aparece na barra superior (fica vermelho nos últimos 5 s). Para mudar o tempo, altere
`app.inatividade.segundos` no `application.properties`.

## Estrutura
```
src/main/java/br/com/equipe3/chamados
├── model/        entidades JPA e enums
├── repository/   Spring Data JPA
├── service/      regras: prioridade/SLA, fluxo, escalonamento automático, dashboard
├── web/          controllers + formulários
└── config/       Spring Security
src/main/resources
├── templates/    telas Thymeleaf
├── schema.sql    DDL MySQL
└── data.sql      carga inicial (seed)
docs/             documento técnico + fluxograma
```
