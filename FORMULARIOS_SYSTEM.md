# Sistema de Formulários - Documentação Completa

> **IMPORTANTE**: Esta documentação é exaustiva e contém TODAS as informações necessárias para reconstruir e entender o sistema de formulários sem depender do histórico de chat. Ela garante a preservação completa do conhecimento sobre o sistema.

---

## 📋 Índice

1. [Visão Geral](#1-visão-geral)
2. [Arquitetura do Sistema](#2-arquitetura-do-sistema)
3. [Schema do Banco de Dados](#3-schema-do-banco-de-dados)
4. [API Endpoints](#4-api-endpoints)
5. [Fluxo de Criação de Formulários](#5-fluxo-de-criação-de-formulários)
6. [Fluxo de Preenchimento e Submissão](#6-fluxo-de-preenchimento-e-submissão)
7. [Sincronização com Supabase](#7-sincronização-com-supabase)
8. [Sistema de Leads](#8-sistema-de-leads)
9. [Exportação e Visualização](#9-exportação-e-visualização)
10. [Multi-Tenant Security](#10-multi-tenant-security)
11. [Configuração e Setup](#11-configuração-e-setup)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Visão Geral

O sistema de formulários é uma plataforma completa para:

- **Criação** de formulários personalizáveis com editor visual
- **Preenchimento** público por leads/clientes
- **Armazenamento** dual (PostgreSQL local + Supabase opcional)
- **Qualificação** automática baseada em pontuação
- **Sincronização** em tempo real entre sistemas
- **Visualização** de todas as respostas e estatísticas

### Tecnologias Utilizadas

| Componente | Tecnologia |
|------------|------------|
| Frontend | React 18 + TypeScript + Vite |
| Backend | Express.js + TypeScript |
| ORM | Drizzle ORM |
| Database Principal | PostgreSQL (Replit) |
| Database Secundário | Supabase (opcional) |
| State Management | Zustand |
| UI Components | Radix UI + Tailwind CSS |

---

## 2. Arquitetura do Sistema

### 2.1 Estrutura de Diretórios

```
├── shared/
│   ├── db-schema.ts              # Schema principal Drizzle (PostgreSQL)
│   └── formularios/
│       └── schema.ts             # Schema específico de formulários
│
├── server/
│   ├── formularios/
│   │   ├── db.ts                 # Conexão com banco de dados
│   │   ├── storage.ts            # Camada de persistência (CRUD)
│   │   ├── routes.ts             # Rotas API básicas
│   │   ├── services/
│   │   │   ├── leadService.ts    # Serviço de gerenciamento de leads
│   │   │   ├── leadSync.ts       # Sincronização submission → lead
│   │   │   ├── leadTracking.ts   # Tracking de eventos de leads
│   │   │   ├── standardFields.ts # Campos padrão do sistema
│   │   │   └── templateSeeder.ts # Seeder de templates
│   │   └── utils/
│   │       ├── caseConverter.ts  # Conversão snake_case ↔ camelCase
│   │       ├── formEnrichment.ts # Enriquecimento de dados
│   │       ├── phoneNormalizer.ts# Normalização de telefones
│   │       ├── slugGenerator.ts  # Geração de slugs únicos
│   │       └── supabaseClient.ts # Cliente Supabase dinâmico
│   │
│   └── routes/
│       ├── formularios.ts             # Rotas básicas
│       ├── formularios-platform.ts    # Rotas da plataforma
│       └── formularios-complete.ts    # Rotas completas (PRINCIPAL)
│
├── src/
│   ├── stores/
│   │   └── formularioStore.ts    # Estado global Zustand
│   └── types/
│       └── formulario.ts         # Tipos TypeScript
```

### 2.2 Fluxo de Dados

```
┌──────────────────────────────────────────────────────────────┐
│                         FRONTEND                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐       │
│  │   Editor    │    │  Formulário │    │   Dashboard │       │
│  │ de Forms    │    │   Público   │    │  de Leads   │       │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘       │
└─────────┼──────────────────┼──────────────────┼──────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌──────────────────────────────────────────────────────────────┐
│                         API LAYER                             │
│  POST/PATCH /api/forms  │  POST /api/submissions  │  GET...  │
└─────────┬──────────────────────┬──────────────────┬──────────┘
          │                      │                  │
          ▼                      ▼                  ▼
┌──────────────────────────────────────────────────────────────┐
│                      STORAGE LAYER                            │
│  ┌─────────────────┐      ┌─────────────────┐                │
│  │   PostgreSQL    │◄────►│    Supabase     │                │
│  │   (Principal)   │      │   (Opcional)    │                │
│  └─────────────────┘      └─────────────────┘                │
└──────────────────────────────────────────────────────────────┘
```

---

## 3. Schema do Banco de Dados

> **NOTA TÉCNICA:** O sistema possui dois arquivos de schema:
> - `shared/db-schema.ts` - Schema principal usado em produção (com slug, multi-tenant)
> - `shared/formularios/schema.ts` - Schema simplificado (backup/referência)
> 
> O storage (`server/formularios/storage.ts`) importa de `db-schema.ts`.

### 3.1 Tabela `forms` (Formulários)

```typescript
// shared/db-schema.ts (SCHEMA PRINCIPAL) - linhas 621-658
export const forms = pgTable("forms", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  title: text("title").notNull(),
  slug: text("slug"),
  description: text("description"),
  welcomeTitle: text("welcome_title"),
  welcomeMessage: text("welcome_message"),
  welcomeConfig: jsonb("welcome_config"),
  questions: jsonb("questions").notNull(),
  elements: jsonb("elements"),
  passingScore: integer("passing_score").notNull().default(0),
  scoreTiers: jsonb("score_tiers"),
  designConfig: jsonb("design_config").default(sql`'{...}'::jsonb`), // Default JSON com cores/tipografia
  completionPageId: uuid("completion_page_id").references(() => completionPages.id, { onDelete: "set null" }),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow(),
  tenantId: text("tenant_id").notNull(),             // Multi-tenant ID
  isPublic: boolean("is_public").default(false),     // Acesso público
}, (table) => ({
  createdAtIdx: index("idx_forms_created_at").on(table.createdAt.desc()),
  completionPageIdx: index("idx_forms_completion_page").on(table.completionPageId),
  tenantIdIdx: index("idx_forms_tenant_id").on(table.tenantId),
  slugTenantIdx: index("idx_forms_slug_tenant").on(table.slug, table.tenantId),
}));
```

### 3.2 Estrutura do Campo `questions` (JSONB)

```typescript
interface Question {
  id: string;
  type: 'text' | 'email' | 'phone' | 'cpf' | 'select' | 'radio' | 'checkbox' | 
        'date' | 'number' | 'textarea' | 'address' | 'file';
  label: string;
  placeholder?: string;
  description?: string;
  required: boolean;
  options?: string[];           // Para select, radio, checkbox
  score?: number;               // Pontuação se respondido corretamente
  correctAnswer?: string;       // Resposta correta (para scoring)
  validation?: {
    min?: number;
    max?: number;
    pattern?: string;
    minLength?: number;
    maxLength?: number;
  };
  conditional?: {
    fieldId: string;
    operator: 'equals' | 'notEquals' | 'contains';
    value: any;
  };
  order: number;
}
```

### 3.3 Estrutura do Campo `designConfig` (JSONB)

```typescript
interface DesignConfig {
  colors: {
    primary: string;      // Cor principal (HSL)
    secondary: string;    // Cor secundária
    background: string;   // Cor de fundo
    text: string;         // Cor do texto
  };
  typography: {
    fontFamily: string;   // Família de fonte
    titleSize: string;    // Tamanho do título
    textSize: string;     // Tamanho do texto
  };
  logo?: string;          // URL do logo
  logoAlignment?: 'left' | 'center' | 'right';
  spacing: 'compact' | 'comfortable' | 'spacious';
}
```

### 3.4 Tabela `form_submissions` (Respostas)

```typescript
// shared/db-schema.ts (SCHEMA PRINCIPAL)
export const formSubmissions = pgTable("form_submissions", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  tenantId: text("tenant_id"),                       // NULLABLE - Multi-tenant ID
  formId: uuid("form_id").notNull().references(() => forms.id, { onDelete: "cascade" }),
  answers: jsonb("answers").notNull(),               // Respostas
  totalScore: integer("total_score").notNull(),      // Pontuação total
  passed: boolean("passed").notNull(),               // Aprovado/Reprovado
  
  // Dados de contato
  contactName: text("contact_name"),
  contactEmail: text("contact_email"),
  contactPhone: text("contact_phone"),
  contactCpf: text("contact_cpf"),
  instagramHandle: text("instagram_handle"),         // Handle do Instagram
  birthDate: date("birth_date"),                     // Data de nascimento
  
  // Dados de endereço
  addressCep: text("address_cep"),
  addressStreet: text("address_street"),
  addressNumber: text("address_number"),
  addressComplement: text("address_complement"),
  addressNeighborhood: text("address_neighborhood"),
  addressCity: text("address_city"),
  addressState: text("address_state"),
  
  createdAt: timestamp("created_at").defaultNow(),
});
```

### 3.5 Tabela `leads` (Leads/Clientes)

```typescript
// shared/formularios/schema.ts
export const leads = pgTable("leads", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  
  // Identificação (tenantId NÃO está na tabela leads - o tenant é determinado pelo formulário)
  telefone: text("telefone").notNull(),
  telefoneNormalizado: text("telefone_normalizado").notNull().unique(),
  nome: text("nome"),
  email: text("email"),
  
  // Origem do lead
  origem: text("origem").default("whatsapp"),
  
  // WhatsApp Data
  whatsappId: text("whatsapp_id"),
  whatsappInstance: text("whatsapp_instance"),
  primeiraMensagemEm: timestamp("primeira_mensagem_em"),
  ultimaMensagemEm: timestamp("ultima_mensagem_em"),
  totalMensagens: integer("total_mensagens").default(0),
  
  // Status do Formulário (tracking real)
  formularioUrl: text("formulario_url"),
  formularioEnviado: boolean("formulario_enviado").default(false),
  formularioEnviadoEm: timestamp("formulario_enviado_em"),
  formularioAberto: boolean("formulario_aberto").default(false),
  formularioAbertoEm: timestamp("formulario_aberto_em"),
  formularioVisualizacoes: integer("formulario_visualizacoes").default(0),
  formularioIniciado: boolean("formulario_iniciado").default(false),
  formularioIniciadoEm: timestamp("formulario_iniciado_em"),
  formularioConcluido: boolean("formulario_concluido").default(false),
  formularioConcluidoEm: timestamp("formulario_concluido_em"),
  
  // Status consolidado (para facilitar queries)
  formStatus: text("form_status").default("not_sent"),
  // Valores: 'not_sent', 'sent', 'opened', 'incomplete', 'completed'
  
  // Qualificação
  pontuacao: integer("pontuacao"),
  statusQualificacao: text("status_qualificacao").default("pending"),
  qualificationStatus: text("qualification_status").default("pending"), // Alias
  motivoReprovacao: text("motivo_reprovacao"),
  
  // Referências
  formularioId: uuid("formulario_id").references(() => forms.id),
  submissionId: uuid("submission_id").references(() => formSubmissions.id),
  
  // Metadados
  ipAddress: text("ip_address"),
  userAgent: text("user_agent"),
  tags: jsonb("tags").default(sql`'[]'::jsonb`),
  observacoes: text("observacoes"),
  
  createdAt: timestamp("created_at").defaultNow(),
  updatedAt: timestamp("updated_at").defaultNow(),
});
```

### 3.6 Tabela `form_tenant_mapping` (Mapeamento Multi-Tenant)

```typescript
// shared/db-schema.ts - linhas 663-676
export const formTenantMapping = pgTable("form_tenant_mapping", {
  formId: uuid("form_id").primaryKey(),
  tenantId: text("tenant_id").notNull(),
  slug: text("slug"),
  companySlug: text("company_slug"),
  isPublic: boolean("is_public").notNull().default(false),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow()
}, (table) => ({
  tenantIdIdx: index("idx_form_mapping_tenant").on(table.tenantId),
  isPublicIdx: index("idx_form_mapping_public").on(table.isPublic),
  slugIdx: index("idx_form_mapping_slug").on(table.slug),
  companySlugIdx: index("idx_form_mapping_company_slug").on(table.companySlug)
}));
// Nota: Permite URLs públicas como /{company-slug}/form/{form-slug}
```

### 3.7 Tabelas Auxiliares

```typescript
// Templates de formulário
export const formTemplates = pgTable("form_templates", {
  id: uuid("id").primaryKey(),
  name: text("name").notNull(),
  description: text("description"),
  designConfig: jsonb("design_config").notNull(),
  questions: jsonb("questions").notNull(),
  isDefault: boolean("is_default").default(false),
});

// Páginas de conclusão personalizadas
export const completionPages = pgTable("completion_pages", {
  id: uuid("id").primaryKey(),
  name: text("name").notNull(),
  title: text("title").default("Obrigado!"),
  successMessage: text("success_message"),
  failureMessage: text("failure_message"),
  showScore: boolean("show_score").default(true),
  logo: text("logo"),
  ctaText: text("cta_text"),
  ctaUrl: text("cta_url"),
});

// Etiquetas WhatsApp para leads
export const whatsappLabels = pgTable("whatsapp_labels", {
  id: uuid("id").primaryKey(),
  nome: text("nome").notNull(),
  cor: text("cor").notNull(),              // HSL string
  formStatus: text("form_status").notNull(),
  qualificationStatus: text("qualification_status"),
  ordem: integer("ordem").default(0),
  ativo: boolean("ativo").default(true),
});
```

---

## 4. API Endpoints

### 4.1 Formulários (CRUD)

| Método | Endpoint | Descrição | Auth |
|--------|----------|-----------|------|
| GET | `/api/forms` | Listar todos os formulários do tenant | ✅ |
| GET | `/api/forms/:id` | Buscar formulário por ID | ✅ |
| GET | `/api/forms/public/:id` | Buscar formulário público (por ID ou slug) | ❌ |
| POST | `/api/forms` | Criar novo formulário | ✅ |
| PATCH | `/api/forms/:id` | Atualizar formulário | ✅ |
| DELETE | `/api/forms/:id` | Deletar formulário | ✅ |

### 4.2 Submissões

| Método | Endpoint | Descrição | Auth |
|--------|----------|-----------|------|
| GET | `/api/submissions` | Listar todas as submissões | ✅ |
| GET | `/api/forms/:id/submissions` | Submissões de um formulário | ✅ |
| POST | `/api/submissions` | Criar submissão (responder) | ❌ |

### 4.3 Templates e Páginas de Conclusão

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/templates` | Listar templates |
| POST | `/api/templates` | Criar template |
| GET | `/api/completion-pages` | Listar páginas de conclusão |
| POST | `/api/completion-pages` | Criar página de conclusão |
| PATCH | `/api/completion-pages/:id` | Atualizar página |

### 4.4 Leads e Tracking

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/leads` | Listar todos os leads |
| GET | `/api/leads/:id` | Detalhes de um lead |
| POST | `/api/leads/track/open` | Registrar abertura de form |
| POST | `/api/leads/track/start` | Registrar início de preenchimento |
| POST | `/api/leads/track/progress` | Registrar progresso |

### 4.5 Headers para Supabase

Para usar Supabase como storage, envie os headers:
```
X-Supabase-URL: https://your-project.supabase.co
X-Supabase-Key: your-anon-key
```

---

## 5. Fluxo de Criação de Formulários

### 5.1 Passo a Passo

1. **Usuário acessa o Editor** → `/formularios/editor`
2. **Cria novo formulário** → `POST /api/forms`
3. **Adiciona campos** → Arrastando do menu lateral
4. **Configura design** → Cores, logo, tipografia
5. **Define pontuação** → Scoring por pergunta
6. **Salva formulário** → `PATCH /api/forms/:id`
7. **Publica** → Define `isPublic: true`

### 5.2 Código de Criação

```typescript
// server/formularios/routes.ts - POST /api/forms
app.post("/api/forms", async (req, res) => {
  const supabaseUrl = req.headers['x-supabase-url'] as string;
  const supabaseKey = req.headers['x-supabase-key'] as string;
  
  const supabase = await getDynamicSupabaseClient(supabaseUrl, supabaseKey);
  
  if (supabase) {
    // Salvar no Supabase
    const snakeData = convertKeysToSnakeCase(req.body);
    const { data, error } = await supabase
      .from('forms')
      .insert(snakeData)
      .select()
      .single();
    
    if (error) throw error;
    return res.status(201).json(convertKeysToCamelCase(data));
  }
  
  // Fallback: PostgreSQL local
  const validatedData = insertFormSchema.parse(req.body);
  const form = await storage.createForm(validatedData);
  res.status(201).json(form);
});
```

### 5.3 Mapeamento Multi-Tenant

Quando um formulário é criado, ele é automaticamente mapeado:

```typescript
// Registrar no form_tenant_mapping para acesso público
await db.insert(formTenantMapping).values({
  formId: form.id,
  tenantId: session.tenantId,
  slug: generateFormSlug(form.title),
  isPublic: true,
});
```

---

## 6. Fluxo de Preenchimento e Submissão

### 6.1 Acesso Público ao Formulário

```
URL: /formulario/{company-slug}/{form-slug}
Ou:  /formulario/{form-uuid}
```

### 6.2 Tracking de Eventos

O sistema rastreia automaticamente:

| Evento | Endpoint | Quando |
|--------|----------|--------|
| Abertura | `/api/leads/track/open` | Formulário é carregado |
| Início | `/api/leads/track/start` | Primeiro campo preenchido |
| Progresso | `/api/leads/track/progress` | Campos são preenchidos |
| Conclusão | `POST /api/submissions` | Formulário enviado |

### 6.3 Código de Submissão

```typescript
// server/formularios/routes.ts - POST /api/submissions
app.post("/api/submissions", async (req, res) => {
  // 1. Resolver tenant_id via form_tenant_mapping
  let tenantId = (req.session as any)?.tenantId;
  
  if (!tenantId) {
    const formMapping = await db
      .select({ tenantId: formTenantMapping.tenantId })
      .from(formTenantMapping)
      .where(eq(formTenantMapping.formId, req.body.formId))
      .limit(1);
    
    tenantId = formMapping[0]?.tenantId;
  }
  
  // 2. Salvar submissão com tenant_id
  const submissionData = { ...req.body, tenantId };
  
  if (supabase) {
    const { data } = await supabase
      .from('form_submissions')
      .insert(convertKeysToSnakeCase(submissionData))
      .select()
      .single();
    
    // 3. Sincronizar com lead automaticamente
    if (data.contact_phone) {
      await leadSyncService.syncSubmissionToLead({
        id: data.id,
        formId: data.form_id,
        tenantId,
        contactPhone: data.contact_phone,
        contactName: data.contact_name,
        totalScore: data.total_score,
        passed: data.passed,
      });
    }
    
    return res.status(201).json(data);
  }
  
  // PostgreSQL local
  const submission = await storage.createFormSubmission(submissionData);
  res.status(201).json(submission);
});
```

### 6.4 Cálculo de Pontuação

```typescript
// Frontend: calculador de score
function calculateScore(answers: Record<string, any>, questions: Question[]): number {
  let totalScore = 0;
  
  for (const question of questions) {
    if (question.score && question.correctAnswer) {
      const userAnswer = answers[question.id];
      if (userAnswer === question.correctAnswer) {
        totalScore += question.score;
      }
    }
  }
  
  return totalScore;
}

// Determinar se passou
const passed = totalScore >= form.passingScore;
```

---

## 7. Sincronização com Supabase

### 7.1 Arquitetura Dual-Storage

O sistema suporta armazenamento dual:

1. **PostgreSQL Local (Principal)**: Sempre disponível
2. **Supabase (Opcional)**: Quando configurado pelo tenant

### 7.2 Configuração do Supabase

```typescript
// Tabela supabase_config no PostgreSQL local
export const supabaseConfig = pgTable("supabase_config", {
  id: serial("id").primaryKey(),
  tenantId: text("tenant_id").notNull().unique(),
  supabaseUrl: text("supabase_url").notNull(),
  supabaseAnonKey: text("supabase_anon_key").notNull(),
  supabaseBucket: text("supabase_bucket").default('receipts'),
});
```

### 7.3 Cliente Dinâmico

```typescript
// server/formularios/utils/supabaseClient.ts
import { createClient } from '@supabase/supabase-js';

export async function getDynamicSupabaseClient(
  url?: string, 
  key?: string
): Promise<SupabaseClient | null> {
  // Prioridade 1: Headers da requisição
  if (url && key) {
    return createClient(url, key);
  }
  
  // Prioridade 2: Buscar do banco por tenant
  // (implementado via getSupabaseClient no formularios-complete.ts)
  
  return null; // Usar PostgreSQL local
}
```

### 7.4 Conversão de Dados

```typescript
// snake_case (Supabase) ↔ camelCase (Frontend)
export function convertKeysToCamelCase(obj: any): any {
  // design_config → designConfig
  // created_at → createdAt
}

export function convertKeysToSnakeCase(obj: any): any {
  // designConfig → design_config
  // createdAt → created_at
}

// Parse JSONB strings
export function parseJsonbFields(obj: any, fields: string[]): any {
  for (const field of fields) {
    if (typeof obj[field] === 'string') {
      obj[field] = JSON.parse(obj[field]);
    }
  }
  return obj;
}
```

### 7.5 Schema do Supabase

Para sincronizar com Supabase, crie as tabelas:

```sql
-- Tabela forms
CREATE TABLE forms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  questions JSONB NOT NULL,
  passing_score INTEGER DEFAULT 0,
  score_tiers JSONB,
  welcome_config JSONB,
  design_config JSONB,
  completion_page_id UUID,
  slug TEXT,
  is_public BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela form_submissions
CREATE TABLE form_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  form_id UUID REFERENCES forms(id) ON DELETE CASCADE,
  tenant_id TEXT NOT NULL,
  answers JSONB NOT NULL,
  total_score INTEGER NOT NULL,
  passed BOOLEAN NOT NULL,
  contact_name TEXT,
  contact_email TEXT,
  contact_phone TEXT,
  contact_cpf TEXT,
  address_cep TEXT,
  address_street TEXT,
  address_number TEXT,
  address_complement TEXT,
  address_neighborhood TEXT,
  address_city TEXT,
  address_state TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS (Row Level Security) para Multi-Tenant
ALTER TABLE forms ENABLE ROW LEVEL SECURITY;
ALTER TABLE form_submissions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Tenant isolation" ON forms
  FOR ALL USING (tenant_id = current_setting('app.tenant_id'));

CREATE POLICY "Tenant isolation" ON form_submissions
  FOR ALL USING (tenant_id = current_setting('app.tenant_id'));
```

---

## 8. Sistema de Leads

### 8.1 Sincronização Automática

Quando uma submissão é criada, o sistema automaticamente:

1. **Normaliza o telefone** (remove formatação)
2. **Busca lead existente** pelo telefone normalizado
3. **Cria ou atualiza lead** com dados da submissão
4. **Atribui etiqueta WhatsApp** baseada no status
5. **Calcula pipeline status** automaticamente

### 8.2 Mapeamento de Status

```typescript
// server/formularios/services/leadSync.ts
function getPipelineStatus(formStatus: string, qualificationStatus: string): string {
  if (qualificationStatus === 'approved') return 'formulario-aprovado';
  if (qualificationStatus === 'rejected') return 'formulario-reprovado';
  
  switch (formStatus) {
    case 'not_sent': return 'contato-inicial';
    case 'sent': return 'formulario-enviado';
    case 'opened': return 'formulario-aberto';
    case 'started': return 'formulario-incompleto';
    case 'completed': return 'formulario-completo';
    default: return 'contato-inicial';
  }
}
```

### 8.3 Atribuição de Etiquetas

```typescript
// Sistema de 3 níveis de matching
// Nível 1: Match exato (formStatus + qualificationStatus)
// Nível 2: Match parcial (apenas formStatus)
// Nível 3: Fallback padrão (not_sent)

const matchingLabel = await db.select()
  .from(whatsappLabels)
  .where(and(
    eq(whatsappLabels.formStatus, formStatus),
    eq(whatsappLabels.qualificationStatus, qualificationStatus),
    eq(whatsappLabels.ativo, true)
  ))
  .limit(1);
```

### 8.4 Labels Padrão do Sistema

O sistema cria automaticamente estas etiquetas no startup:

| Label | formStatus | qualificationStatus | Cor |
|-------|------------|---------------------|-----|
| Contato inicial | not_sent | - | Cinza |
| Formulário incompleto | started | - | Amarelo |
| Aprovado formulário | completed | approved | Verde |
| Reprovado formulário | completed | rejected | Vermelho |
| CPF aprovado | - | - | Rosa |
| CPF reprovado | - | - | Azul |
| Reunião pendente | - | - | Laranja |
| Reunião completa | - | - | Azul |
| Consultor | - | - | Roxo |

---

## 9. Exportação e Visualização

### 9.1 Endpoints de Exportação

| Endpoint | Formato | Descrição |
|----------|---------|-----------|
| GET `/api/export/forms` | JSON | Exportar todos os formulários |
| GET `/api/export/submissions/:formId` | CSV/Excel | Exportar respostas |
| GET `/api/export/leads` | CSV/Excel | Exportar leads |

### 9.2 Dashboard de Visualização

O dashboard mostra:

- **Lista de Formulários**: Com contador de respostas
- **Detalhes de Submissões**: Todas as respostas de um form
- **Pipeline de Leads**: Kanban com status
- **Estatísticas**: Taxa de conversão, tempo médio

### 9.3 Enrichment de Formulários

```typescript
// server/formularios/utils/formEnrichment.ts
export async function enrichFormsWithSubmissionCount(
  supabase: SupabaseClient | null,
  forms: Form[]
): Promise<Form[]> {
  // Adiciona submissionCount a cada formulário
  for (const form of forms) {
    if (supabase) {
      const { count } = await supabase
        .from('form_submissions')
        .select('*', { count: 'exact', head: true })
        .eq('form_id', form.id);
      form.submissionCount = count || 0;
    } else {
      const submissions = await storage.getFormSubmissions(form.id);
      form.submissionCount = submissions.length;
    }
  }
  return forms;
}
```

---

## 10. Multi-Tenant Security

### 10.1 Isolamento de Dados

Todo dado é isolado por `tenant_id`:

```typescript
// SEMPRE filtrar por tenant_id em queries
const forms = await db
  .select()
  .from(forms)
  .where(eq(forms.tenantId, session.tenantId));
```

### 10.2 Acesso Público Seguro

Para formulários públicos, o sistema:

1. Verifica se `isPublic = true`
2. Resolve tenant via `form_tenant_mapping`
3. Impede acesso a forms privados
4. Detecta colisões de slug entre tenants

```typescript
// Segurança: Verificar colisões de slug
if (!isUUID) {
  const allMatches = await db.select()
    .from(formTenantMapping)
    .where(eq(formTenantMapping.slug, formIdOrSlug));
  
  if (allMatches.length > 1) {
    console.warn('Multiple tenants have same slug - refusing access');
    return res.status(404).json({ error: 'Form not found' });
  }
}
```

### 10.3 Preview para Owners

Owners podem visualizar seus forms mesmo não públicos:

```typescript
if (sessionTenantId) {
  const ownerForm = await db.select()
    .from(forms)
    .where(and(
      eq(forms.id, formId),
      eq(forms.tenantId, sessionTenantId)
    ));
  
  if (ownerForm.length > 0) {
    return res.json(ownerForm[0]); // Preview allowed
  }
}
```

---

## 11. Configuração e Setup

### 11.1 Variáveis de Ambiente

```bash
# Obrigatórias
DATABASE_URL=postgresql://...
JWT_SECRET=sua-chave-secreta-32-chars

# Opcionais (Supabase)
REACT_APP_SUPABASE_URL=https://project.supabase.co
REACT_APP_SUPABASE_ANON_KEY=eyJ...

# Opcionais (Redis cache)
REDIS_URL=redis://...
REDIS_TOKEN=...
```

### 11.2 Inicialização do Banco

```bash
# Criar tabelas
npm run db:push

# Ou forçar (cuidado!)
npm run db:push --force
```

### 11.3 Seed de Dados Iniciais

O sistema executa automaticamente no startup:

```typescript
// server/lib/databaseSeed.ts
export async function initializeDatabase() {
  // 1. Criar labels padrão
  await seedDefaultLabels();
  
  // 2. Criar formulário de demonstração
  await seedDemoForm();
  
  // 3. Auto-selecionar formulário ativo
  await selectActiveForm();
}
```

### 11.4 Workflow de Desenvolvimento

```bash
# Iniciar servidor (dev)
npm run dev

# Build para produção
npm run build

# Iniciar produção
npm run start
```

---

## 12. Troubleshooting

### 12.1 Formulário não aparece no preenchimento

1. Verificar se `isPublic = true`
2. Verificar se existe no `form_tenant_mapping`
3. Verificar logs do servidor para erros

### 12.2 Submissões não sincronizam com Supabase

1. Verificar se credenciais estão configuradas em `supabase_config`
2. Verificar se tenant está autenticado
3. Verificar headers `X-Supabase-URL` e `X-Supabase-Key`

### 12.3 Leads não são criados

1. Verificar se submission tem `contactPhone`
2. Verificar se `tenant_id` está definido
3. Verificar logs de `[LeadSync]`

### 12.4 Etiquetas não são atribuídas

1. Verificar se existem labels na tabela `whatsapp_labels`
2. Verificar se `formStatus` e `qualificationStatus` correspondem
3. Executar seed: `npm run db:push`

### 12.5 Colisão de slugs

Se dois tenants têm o mesmo slug:
- Formulário retorna 404 por segurança
- Solução: Usar UUID em vez de slug
- Ou: Adicionar `companySlug` único

---

## 📌 Resumo de Arquivos Críticos

| Arquivo | Função |
|---------|--------|
| `shared/formularios/schema.ts` | Schema do banco de dados |
| `shared/db-schema.ts` | Schema principal (leads, labels, etc) |
| `server/formularios/storage.ts` | CRUD de persistência |
| `server/formularios/routes.ts` | API endpoints básicos |
| `server/routes/formularios-complete.ts` | API endpoints completos |
| `server/formularios/services/leadSync.ts` | Sincronização submission → lead |
| `server/formularios/utils/supabaseClient.ts` | Cliente Supabase dinâmico |
| `server/formularios/utils/caseConverter.ts` | Conversão de cases |
| `src/stores/formularioStore.ts` | Estado global frontend |
| `src/types/formulario.ts` | Tipos TypeScript |

---

## 📝 Changelog

- **2024-12**: Adição de campos CPF, pipeline_status automático
- **2025-01**: Modo Supabase-only, colisão de slugs
- **2025-06**: Documentação exaustiva criada

---

> **Esta documentação é mantida atualizada e deve ser consultada sempre que houver dúvidas sobre o funcionamento do sistema de formulários.**
