# Análise Técnica da Suíte de Testes Automatizados (Playwright)

Este documento apresenta a revisão técnica do repositório `Teste-de-software` (diretório `playwright-saucedemo`), avaliando os testes automatizados desenvolvidos com **Playwright** e **TypeScript** entre as aulas 29 e 38 sobre as aplicações **SauceDemo** (interface web) e **JSONPlaceholder** (API REST).

---

## 1. Diagnóstico Estrutural e de Configuração

A inspeção da raiz do projeto e do arquivo `playwright.config.ts` aponta quatro falhas de configuração que impedem a execução imediata da suíte e comprometeriam os resultados em ambiente local e de CI:

1. **Desalinhamento do `testDir`:** O `playwright.config.ts` da raiz aponta para `testDir: './tests'`, enquanto os 10 módulos da suíte estão dentro de `./playwright-saucedemo`. Além disso, há arquivos de configuração e testes iniciais soltos na raiz, gerando ambiguidade sobre qual diretório deve ser executado.
2. **Ausência de `baseURL` ativa:** A opção `baseURL` está comentada no `playwright.config.ts`. Como praticamente todos os testes de interface usam rotas relativas (`await page.goto('/')` e `await expect(page).toHaveURL('/inventory.html')`), a execução falha logo na primeira navegação por falta de host base.
3. **Atributo de teste não configurado (`testIdAttribute`):** O SauceDemo utiliza `data-test` em vez do padrão `data-testid` do Playwright. Como `testIdAttribute: 'data-test'` não foi definido no bloco global `use` do `playwright.config.ts`, todas as chamadas `page.getByTestId(...)` utilizadas a partir da Aula 33 falham por timeout. Na Aula 38, houve uma tentativa de contorno chamando `selectors.setTestIdAttribute(...)` dentro da fixture `sessaoStandardUser`, o que resolve apenas os testes que importam aquela fixture e deixa o restante da suíte quebrado.
4. **Arquivos duplicados e ausência de scripts:** O repositório versiona cópias com sufixo `(1)` (`32-evidencias-de-falha.spec (1).ts`, `35-tipos-de-asserts.spec (1).ts` e `InventoryPage (1).ts`) e o arquivo `.DS_Store`. Isso faz o runner executar casos idênticos em duplicidade e cria risco de importação de versões divergentes de Page Objects. Além disso, o `package.json` está com `"scripts": {}` vazio.

---

## 2. Mapeamento dos Módulos Analisados

| Módulo / Arquivos | Escopo Coberto | Principais Problemas Identificados |
| :--- | :--- | :--- |
| **Aula 29**<br>`29-api-jsonplaceholder.spec.ts` | 8 testes de API REST (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `404`) com fixture `request` | Validação de SLA de rede (`3000ms`) misturada a teste funcional; medição com `Date.now()`; validação fraca no `PATCH`; execução repetida nos 3 navegadores. |
| **Aulas 30 e 31**<br>`30-primeiro-teste.spec.ts`<br>`31-execucao-e-depuracao.spec.ts` | 4 testes introdutórios de navegação, login válido/inválido e depuração | Duplicação literal do teste de login válido entre os arquivos; mistura de seletores CSS (`#id`, `.classe`) com `[data-test]`; `page.pause()` comentado no código. |
| **Aula 32**<br>`32-organizacao-e-tags.spec.ts`<br>`32-evidencias-de-falha.spec.ts` (+ cópia) | 6 testes únicos (7 com duplicata) sobre `describe`, tags, `skip` e `fail` | Arquivo duplicado `(1).ts`; `test.use` redundante; `test.skip` artificial no WebKit; falta de `beforeEach` no carrinho; divergência com o config sobre vídeo/screenshot. |
| **Aula 33**<br>`33-localizadores-login.spec.ts`<br>`33-localizadores-produtos.spec.ts` | 12 testes comparando estratégias de localização e encadeamento | Repetição de 6 testes idênticos variando apenas o seletor; uso de XPath acoplado à árvore DOM (`ancestor::div`). |
| **Aula 34**<br>`34-acoes-do-usuario.spec.ts` | 7 testes cobrindo `fill`, `press`, `selectOption`, `hover`, `check` e histórico | Uso de `page.setContent()` com HTML sintético fora da aplicação; assert de `hover` acoplado a cores RGB exatas; `delay` fixo em digitação. |
| **Aula 35**<br>`35-tipos-de-asserts.spec.ts` (+ cópia) | 11 testes únicos (22 com duplicata) sobre asserts *web-first*, genéricos e `.soft` | Arquivo duplicado `(1).ts`; teste unitário puro (`toBe vs toEqual`) sem navegador em suíte E2E; acoplamento a valores e quantidades fixas. |
| **Aula 36**<br>`36-esperas-e-asserts.spec.ts` | 6 testes sobre *auto-waiting*, `waitForURL`, `waitForLoadState` e `waitForResponse` | `waitForLoadState('load')` redundante após troca de rota SPA; filtro de `waitForResponse` frágil a *hashes* de build; timeouts de `15_000` repetidos manualmente. |
| **Aula 37**<br>`37-pom-saucedemo.spec.ts`<br>`pages/*.ts` (+ cópia) | 8 testes estruturados com Page Object Model (`Login`, `Inventory`, `Cart`, `Checkout`) | Cópia `InventoryPage (1).ts`; localizadores inconsistentes (`getByPlaceholder` no checkout vs `getByTestId` nas demais); métodos ociosos; asserts assimétricos. |
| **Aula 38**<br>`38-data-driven.spec.ts`<br>`38-fixtures-e-storage-state.spec.ts`<br>`38-hooks.spec.ts` + suporte | 17 testes aplicando fixtures customizadas, `storageState`, *data-driven* e hooks | Condicional `if/else` dentro de teste parametrizado; `mode: 'serial'` desativando paralelismo sem necessidade; fixture sem teardown; screenshot manual redundante. |

---

## 3. Análise Detalhada por Critério Técnico

### 3.1. Localizadores (*Locators*)
* **Problema:** Uso de seletores CSS presos a IDs e classes de estilização (`#user-name`, `.submit-button`, `.title`) e XPath dependente da árvore HTML (`//div[text()="Sauce Labs Backpack"]/ancestor::div[@class="inventory_item"]//button`) nas aulas iniciais. Na camada POM (Aula 37), há inconsistência: `LoginPage` e `InventoryPage` usam `getByTestId` e `getByRole`, enquanto `CheckoutPage` recorre a `getByPlaceholder('First Name')`, `getByPlaceholder('Last Name')` e `getByPlaceholder('Zip/Postal Code')`.
* **Justificativa:** Seletores CSS e XPath quebram diante de refatorações de layout que não alteram a regra de negócio. Já `getByPlaceholder` acopla o teste ao texto de interface e ao idioma: qualquer ajuste de microcopy ou internacionalização quebra o checkout, mesmo havendo atributos `data-test` estáveis nesses campos.
* **Correção:** Remover seletores CSS/XPath dos testes funcionais e padronizar todas as Page Objects com `getByRole` (para validar acessibilidade e semântica de botões e links) e `getByTestId` (para inputs e contêineres de dados).

### 3.2. Ações do Usuário (*User Actions*)
* **Problema:** Em `34-acoes-do-usuario.spec.ts`, o teste de `hover` valida códigos RGB literais (`rgb(24, 88, 58)` e `rgb(61, 220, 145)`) via `toHaveCSS`; o teste de `check/uncheck` injeta HTML estático com `page.setContent(...)` em vez de exercitar a aplicação real; e `pressSequentially` aplica `{ delay: 20 }`.
* **Justificativa:** Validar estilos CSS computados com cores RGB exatas gera falsos negativos diante de ajustes visuais no tema. O uso de `page.setContent()` testa um documento isolado sem validar a integração real da aplicação, e atrasos artificiais por tecla aumentam desnecessariamente o tempo de execução.
* **Correção:** Restringir `pressSequentially` a campos reais com *debounce*/autocomplete, evitar asserções de cor RGB literal em fluxos funcionais e manter testes de componentes isolados fora da suíte E2E.

### 3.3. Asserções (*Assertions*)
* **Problema:** Em `35-tipos-de-asserts.spec.ts`, o teste `toBe vs toEqual` não recebe `page` nem abre navegador, comparando apenas objetos JavaScript em memória. Também ocorrem asserções redundantes em sequência (`toHaveURL('/inventory.html')` seguido de `toHaveURL(/inventory/)`) e acoplamento a valores fixos do catálogo (`toHaveCount(6)`, `$7.99`, `$49.99`, `$39.98`).
* **Justificativa:** Rodar testes unitários síncronos dentro de uma suíte configurada para múltiplos navegadores (`chromium`, `firefox`, `webkit`) desperdiça recursos de inicialização de *workers* e mistura camadas da pirâmide de testes. Valores literais fixos aumentam o custo de manutenção caso o catálogo mude.
* **Correção:** Separar testes de lógica pura em uma suíte unitária sem navegador, eliminar verificações duplicadas e validar ordenações e cálculos dinamicamente a partir dos valores extraídos da tela.

### 3.4. Esperas e Sincronização (*Auto-Waiting* e *Explicit Waits*)
* **Problema:** Em `36-esperas-e-asserts.spec.ts`, o teste `waitForLoadState` chama `await page.waitForURL('**/inventory.html', { timeout: 15_000 })` e imediatamente executa `await page.waitForLoadState('load')`. No teste `waitForResponse`, o filtro busca a substring `'sauce-backpack'` na URL da imagem. Além disso, timeouts de `15_000` são repetidos manualmente para o `performance_glitch_user`.
* **Justificativa:** Em aplicações SPA como o SauceDemo, a troca de rota ocorre no cliente via History API sem disparar um novo ciclo `load` completo do documento, tornando `waitForLoadState('load')` redundante. Já o filtro por nome literal de asset quebra facilmente se o build incluir *hashes* nos arquivos (ex.: `sauce-backpack.8f92a.jpg`).
* **Correção:** Confiar nos asserts *web-first* (`await expect(locator).toBeVisible()`) e no *auto-waiting* nativo do Playwright para sincronizar a renderização, centralizando timeouts específicos de perfis lentos na massa de dados.

### 3.5. Organização com Page Object Model (POM)
* **Problema:** Além da cópia `InventoryPage (1).ts`, há assimetria entre as classes: `LoginPage` e `InventoryPage` encapsulam validações (`validarMensagemDeErro`, `validarQueEstaAberta`), enquanto `CheckoutPage` expõe apenas `Locator` públicos e delega todos os `expect` para os arquivos `.spec.ts`. Ainda, `CartPage` declara os métodos `removerItem` e `continuarComprando`, que nunca são utilizados (código morto).
* **Justificativa:** A falta de um contrato uniforme entre as Page Objects dificulta a leitura e a manutenção, pois não fica claro onde residem as verificações de tela. Métodos ociosos aumentam a superfície de manutenção sem cobertura real.
* **Correção:** Excluir `InventoryPage (1).ts`, extrair uma classe base (`BasePage`) com métodos comuns, uniformizar o padrão de validações entre todas as páginas e cobrir ou remover os métodos não utilizados de `CartPage`.

### 3.6. Fixtures, Massa de Dados (*Data-Driven*) e Hooks
* **Problema:**
  1. **Fixture sem teardown (`fixtures.ts`):** `sessaoStandardUser` cria arquivos em `.auth/` antes do `await use(arquivo)`, mas não limpa os arquivos temporários após o `use()`.
  2. **Asserção dentro de fixture (`fixtures.ts`):** `usuarioLogado` executa `await inventoryPage.validarQueEstaAberta()` no setup, fazendo falhas de autenticação parecerem erro de infraestrutura em vez de falha de teste.
  3. **Condicional em teste parametrizado (`38-data-driven.spec.ts`):** O array `todosOsUsuarios` mistura perfis válidos e bloqueados, exigindo `if (usuario.podeLogar) { ... } else { ... }` dentro do teste. Além disso, `problem_user`, `error_user` e `visual_user` são testados apenas no login, sem validar seus defeitos específicos.
  4. **Execução serial e screenshot redundante (`38-hooks.spec.ts`):** Uso de `test.describe.configure({ mode: 'serial' })` apenas para ordenar `console.log`, e captura manual de screenshot no `afterEach` duplicando o recurso nativo do config.
* **Justificativa:** Condicionais `if/else` dentro de testes reduzem o determinismo e a legibilidade. O modo `serial` anula o paralelismo do Playwright e cria dependência entre testes independentes.
* **Correção:** Adicionar limpeza no teardown da fixture de worker (e incluir `.auth/` no `.gitignore`); manter asserções fora das fixtures; separar a massa de login em `usuariosAutorizados` e `usuariosBloqueados`; remover `mode: 'serial'` e o screenshot manual do `afterEach`.

### 3.7. Automação de API
* **Problema:** Em `29-api-jsonplaceholder.spec.ts`, o primeiro teste valida SLA de rede (`duracao < 3000ms`) medido com `Date.now()` contra uma API pública externa. No `PATCH`, a preservação dos campos não alterados é validada apenas com `expect(post.body).toBeTruthy()`. Por fim, sem um projeto dedicado no `playwright.config.ts`, os 8 testes de API rodam três vezes (uma por navegador).
* **Justificativa:** Misturar requisitos de latência de rede externa em testes funcionais de contrato gera *flakiness* por oscilação de rede; `Date.now()` usa relógio de parede, enquanto `performance.now()` oferece precisão monotônica. No `PATCH`, `toBeTruthy()` verifica apenas se o campo não está vazio, sem garantir que o conteúdo original foi preservado.
* **Correção:** Criar um projeto `api` dedicado no `playwright.config.ts` (sem abrir navegadores), separar testes de performance de testes funcionais e validar o `PATCH` comparando o recurso resultante contra o estado obtido via `GET` prévio.

### 3.8. Observabilidade, Depuração e Relatórios
* **Problema:** Os comentários em `32-organizacao-e-tags.spec.ts` afirmam que `screenshot` e `video` estão habilitados no `playwright.config.ts`, mas nenhuma dessas opções existe lá. Além disso, `trace: 'on-first-retry'` com `retries: process.env.CI ? 2 : 0` impede a geração de traces em execuções locais. Testes com falha proposital (`test.fail()`) e gravação contínua (`screenshot: 'on'`, `video: 'on'`) e um `test.skip` artificial no WebKit permanecem na suíte principal.
* **Justificativa:** Sem trace ativo em falhas locais (`retain-on-failure`), perde-se o histórico visual de ações e rede no Trace Viewer. Manter testes didáticos de falha proposital com mídia sempre ativa na suíte principal consome disco e distorce métricas de execução.
* **Correção:** Habilitar `trace: 'retain-on-failure'`, `screenshot: 'only-on-failure'` e `video: 'retain-on-failure'` no `playwright.config.ts`; filtrar `@didatico` da execução padrão e remover o `skip` artificial no WebKit.

---

## 4. Investigação com Recursos de Execução, Debug e Reports

* **Descoberta estática (`npx playwright test --list`):** Evidencia antes da execução o erro de apontamento do `testDir` na raiz, os arquivos duplicados `(1).ts` e a multiplicação dos testes de API pelos três motores de navegação.
* **Filtragem por tags (`--grep` / `--grep-invert`):** Permite executar apenas o caminho crítico (`npx playwright test --grep @smoke`) e excluir demonstrações didáticas que falham propositalmente (`--grep-invert @didatico`).
* **UI Mode e Playwright Inspector (`--ui` e `--debug`):** O modo `--ui` expõe imediatamente a falha de resolução de URL sem `baseURL` e o travamento dos seletores `getByTestId` antes da definição de `testIdAttribute: 'data-test'`. O `--debug` (ou `await page.pause()`) permite testar seletores semânticos (`getByRole`) em tempo real.
* **Relatório HTML e Trace Viewer (`npx playwright show-report`):** Com `trace: 'retain-on-failure'`, cada falha anexa um pacote `.zip` que permite inspecionar a linha do tempo de *actionability*, o atraso de rede do `performance_glitch_user` (Aula 36) e os múltiplos erros acumulados pelas *soft assertions* (Aula 35).

---

## 5. Sugestões de Correção

### 5.1. `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './playwright-saucedemo',
  testIgnore: ['**/*(1)*'],
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: [['list'], ['html', { open: 'never' }]],

  use: {
    baseURL: process.env.BASE_URL || 'https://www.saucedemo.com',
    testIdAttribute: 'data-test',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    {
      name: 'api',
      testMatch: /29-api-.*\.spec\.ts/,
      use: {
        baseURL: 'https://jsonplaceholder.typicode.com',
      },
    },
    {
      name: 'chromium',
      testIgnore: /29-api-.*\.spec\.ts/,
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      testIgnore: /29-api-.*\.spec\.ts/,
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      testIgnore: /29-api-.*\.spec\.ts/,
      use: { ...devices['Desktop Safari'] },
    },
  ],
});
```

### 5.2. `package.json` (scripts)

```json
{
  "scripts": {
    "test": "playwright test --grep-invert @didatico",
    "test:api": "playwright test --project=api",
    "test:smoke": "playwright test --grep @smoke",
    "test:ui": "playwright test --ui",
    "test:debug": "playwright test --debug",
    "report": "playwright show-report"
  }
}
```

### 5.3. Padronização de Localizadores em `CheckoutPage.ts`

```typescript
constructor(page: Page) {
  this.page = page;
  this.campoNome = page.getByTestId('firstName');
  this.campoSobrenome = page.getByTestId('lastName');
  this.campoCep = page.getByTestId('postalCode');
  this.botaoContinuar = page.getByTestId('continue');
  this.mensagemErro = page.getByTestId('error');

  this.subtotal = page.getByTestId('subtotal-label');
  this.imposto = page.getByTestId('tax-label');
  this.total = page.getByTestId('total-label');
  this.botaoFinalizar = page.getByRole('button', { name: 'Finish' });

  this.tituloConclusao = page.getByTestId('complete-header');
  this.botaoVoltarParaProdutos = page.getByRole('button', { name: 'Back Home' });
}
```

### 5.4. Teardown na Fixture (`fixtures.ts`) e Separação Data-Driven (`38-data-driven.spec.ts`)

```typescript
// fixtures.ts — limpeza do arquivo temporário no teardown do worker
sessaoStandardUser: [
  async ({ browser }, use, workerInfo) => {
    const pastaAuth = path.resolve(__dirname, '../../../.auth');
    const arquivo = path.join(pastaAuth, `standard_user-${workerInfo.parallelIndex}.json`);
    fs.mkdirSync(pastaAuth, { recursive: true });

    const contexto = await browser.newContext({ baseURL: workerInfo.project.use.baseURL });
    const page = await contexto.newPage();

    const loginPage = new LoginPage(page);
    await loginPage.acessar();
    await loginPage.login(usuarios.standard.usuario, usuarios.standard.senha);
    await new InventoryPage(page).validarQueEstaAberta();

    await contexto.storageState({ path: arquivo });
    await contexto.close();

    await use(arquivo);

    if (fs.existsSync(arquivo)) {
      fs.unlinkSync(arquivo);
    }
  },
  { scope: 'worker' },
],
```

```typescript
// 38-data-driven.spec.ts — fluxos separados sem condicionais if/else
test.describe('Aula 38: login com usuários autorizados', () => {
  for (const usuario of usuariosAutorizados) {
    test(`deve autenticar ${usuario.usuario} (${usuario.descricao})`, async ({
      loginPage,
      inventoryPage,
    }) => {
      await loginPage.acessar();
      await loginPage.login(usuario.usuario, usuario.senha);

      const timeout = usuario.timeoutLogin ?? 5_000;
      await expect(inventoryPage.titulo).toHaveText('Products', { timeout });
      await expect(inventoryPage.produtos).toHaveCount(6);
    });
  }
});

test.describe('Aula 38: bloqueio de usuários inválidos', () => {
  for (const usuario of usuariosBloqueados) {
    test(`deve recusar ${usuario.usuario} (${usuario.descricao})`, async ({ loginPage }) => {
      await loginPage.acessar();
      await loginPage.login(usuario.usuario, usuario.senha);
      await loginPage.validarMensagemDeErro(usuario.mensagemErro);
    });
  }
});
```