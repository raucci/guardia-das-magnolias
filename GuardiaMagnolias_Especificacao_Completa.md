# ESPECIFICAÇÃO DE PROJETO: GUARDIÃ DAS MAGNÓLIAS

**Documento de Requisitos, Arquitetura e Regras de Negócio**

*Versão para Engenharia e Geração de Código (Prompt Master / Deep Thinking)*

## 1. VISÃO GERAL E PROPÓSITO

* **Nome do Projeto:** Guardiã das Magnólias — Cuidando com Amor

* **Localização Operacional:** Viseu, Portugal

* **Objetivo Primário:** Automatizar o registo de ponto, apuramento semanal de horas trabalhadas, faturação aos clientes familiares e cálculo do repasse financeiro/margem de lucro da gestora.

* **Público-Alvo das Cuidadoras:** Faixa etária entre 45 e 52 anos, usuárias ativas de redes sociais (Reels/WhatsApp/OLX), com preferência por interfaces limpas, fontes grandes, teclado numérico visível e retorno visual imediato (gratificação por término de tarefa).

* **Plataforma:** Aplicação Web Progressiva (PWA / SPA) em ficheiro único ou arquitetura React + Supabase, 100% otimizada para smartphones (Mobile First) com suporte a modo offline defensivo (`localStorage`) e sincronização em nuvem via Supabase.

## 2. IDENTIDADE VISUAL & INTERFACE (AMOLED DARK MODE)

* **Tema Visual:** Modo Noturno AMOLED Puro (`#000000`).

* **Justificativa de Design:** Conforto ocular para cuidadoras em turnos noturnos de vigília (ex.: 19h00 às 09h00), economia de bateria em telas OLED e leitura de alto contraste sem cansaço visual.

* **Paleta de Cores Recomendada:**

  * Background Primário: `#000000` (Preto puro)

  * Superfícies / Cards: `#121212` e `#181818` (Cinza carvão profundo com bordas subtis em tom sépia/ouro envelhecido `#2A2620`)

  * Tipografia Primária: `#EDEDED` (Branco suave)

  * Tipografia Secundária: `#A0A0A0` (Cinza neutro)

  * Acentos Botânicos (Magnólia): Rosa pétala suave (`#D99B9B`), Ouro clássico (`#C5A059`) e Verde sálvia profundo (`#3A5A40` / `#4E7A56`)

  * Estados de Ação:

    * Botão Iniciar: Gradiente verde profundo com ícone de sol (`#233827` a `#3A5A40`)

    * Botão Terminar Turno: Gradiente carmim/rosa vibrante (`#DC2626` a `#BE123C`) com efeito pulsante

    * Sucesso / Dinheiro: Verde esmeralda vivo (`#10B981` / `#34D399`)

## 3. ATORES DO SISTEMA & PERFIS

### 3.1. Cuidadoras Cadastradas

1. **Ana (Gestora e Cuidadora Operacional)**

   * Papel: Administradora Geral + Cuidadora ativa em turnos diurnos.

   * Taxa Horária Padrão (Recebimento operacional): 6,00 € / hora.

   * Foto / Avatar: Avatar SVG gerado dinamicamente pelas iniciais.

   * Privilégios: Acesso irrestrito a relatórios financeiros, cálculo de margem líquida, edição de pontos retroativos, criação de novas cuidadoras e envio de extratos para WhatsApp.

2. **Carla**

   * Papel: Cuidadora de Confiança.

   * Taxa Horária Padrão: 6,00 € / hora.

   * Foto / Avatar: Avatar SVG gerado dinamicamente pelas iniciais.

3. **Helena**

   * Papel: Cuidadora de Confiança.

   * Taxa Horária Padrão: 6,00 € / hora.

   * Foto / Avatar: Avatar SVG gerado dinamicamente pelas iniciais.

4. **Admin Dev (Suporte Técnico & Manutenção)**

   * Papel: Suporte Técnico & Manutenção (Modo Demo).

   * Contacto Demo: `+351 900 000 000`

   * E-mail Demo: `demo@example.com`

   * Privilégio: Possui chave-mestra no sistema para reset de senhas, auditoria de horas brutas e bypass de travamento.

## 4. CASAS, VALORES CONTRATUAIS & MARGEM FINANCEIRA

| ID | Nome da Casa / Residência | Valor Cobrado da Família | Valor Pago à Cuidadora | 
| ----- | ----- | ----- | ----- | 
| **1** | **Casa 1 (Noite)** | 6,00 € / hora | 6,00 € / hora | 
| **2** | **Casa 2 (Dia)** | 6,50 € / hora | 6,50 € / hora | 
| **3** | **Casa 3 (Turnos)** | 7,50 € / hora | 6,00 € / hora (ou 7,50 €/h no modo repasse integral) | 

*Nota: Quando a gestora assume o plantão ela mesma, recebe o valor integral cobrado da família (ex.: 7,50 €/h na Casa 3).*

## 5. REGRAS DE PONTO, ARREDONDAMENTO E TURNOS NOTURNOS

### 5.1. Regra de Tolerância e Chegada Antecipada (Autocarro)

* **Premissa:** As cuidadoras têm escalas contratuais fixas (ex.: 09h30 às 21h30 = 12 horas). Devido aos horários do transporte público em Viseu, chegam frequentemente com 15 a 20 minutos de antecedência ou atraso.

* **Regra de Faturação:** Não se cobra frações extras de antecedência da família sem solicitação explícita.

* **Regra de Atraso Compensado:** "Se entrou às 09h15 (15 min atrasada), compensa saindo às 21h15". As horas contratuais devem resultar em **hora cheia** no somatório final do turno contratado.

### 5.2. Trava de Segurança contra Arredondamento Falso (Mínimo de Turno)

* **Problema Identificado:** Iniciar e encerrar o turno com 1 minuto de intervalo gerava o arredondamento imediato de 1 hora inteira de serviço, preciso corrgir isso.

* **Regra de Validação:**

  * Se o tempo total do turno for **inferior a 15 minutos**:

    * O sistema exibe um aviso: *"Turno de apenas \[X\] minutos. Deseja cancelar este registo ou confirmar como turno avulso?"*.

    * Caso descartado, o turno não é faturado (0h).

  * Para turnos regulares, o algoritmo calcula o tempo decorrido em minutos reais e converte para horas inteiras com base no cumprimento do horário acordado.

### 5.3. Suporte Completo a Turnos Noturnos (Travessia de Meia-Noite)

* Existem turnos de vigília das **19h00 às 09h00 (14 horas)**.

* **Tratamento de Dados:** Todo e qualquer registo (`start` e `end`) deve ser gravado obrigatoriamente como carimbo temporal completo em formato ISO 8601 (`YYYY-MM-DDTHH:mm:ssZ`), garantindo que o cálculo de diferença milissegundos $\rightarrow$ horas nunca gere números negativos ou falhas no encerramento no dia seguinte.

## 6. FLUXO DE USUÁRIO & EXPERIÊNCIA DE USO (UX)

### 6.1. Tela Inicial de Seleção de Cuidadora

* Exibição em cards grandes verticais com a foto de perfil em alta definição, nome destacado.

* Ao clicar na sua foto, a cuidadora é direcionada à tela de PIN.

### 6.2. Autenticação por PIN

* Foto da cuidadora no topo com saudação acolhedora: *"Olá, \[Nome\]!"*.

* 4 indicadores circulares de dígito preenchidos dinamicamente.

* Teclado numérico ergonómico com botões de área de toque ampla ($60 \times 60\text{ px}$ mínimo) e feedback tátil/visual.

* Botão para alteração voluntária de PIN pela própria cuidadora (digitando PIN atual e novo PIN de 4 dígitos).

* Bypass/Recuperação: O painel da Gestora (Admin) possui função para restaurar qualquer PIN para o padrão `1234`.

### 6.3. Tela de Plantão da Cuidadora

* **Estado 1: Fora de Plantão**

  * Seletor de botões claros para escolher a residência de atendimento:

    * `[👵 Casa 1 (Noite)]`

    * `[🏡 Casa 2 (Dia)]`

    * `[👴 Casa 3 (Turnos)]`

  * Botão de Ação Primária Verde: **\[ INICIAR PLANTÃO ☀️ \]**

* **Estado 2: Em Plantão Ativo**

  * Destaque com indicador visual animado (pulso verde vivo): *"Plantão em Andamento"*.

  * Identificação clara da residência e hora precisa de entrada.

  * Cronómetro digital em contagem progressiva (`HH:MM:SS`).

  * Indicador de remuneração proporcional acumulada em tempo real com base nos 6,00 €/h da cuidadora.

  * Botão Vermelho Gigante: **\[ TERMINAR TURNO 🏁 \]**.

* **Estado 3: Explosão de Dopamina ao Encerrar Turno**

  * Disparo imediato de chuva quádrupla de confetes coloridos (`canvas-confetti`).

  * Emissão de acorde harmónico sintetizado de vitória através da *Web Audio API* (sem necessidade de carregar arquivos externos de áudio `.mp3`).

  * Exibição de Modal Comemorativo de Conclusão:

    * Total exato de horas computadas.

    * Valor bruto ganho no turno (ex.: *72,00 €*).

    * Mensagem de reconhecimento: *"Excelente trabalho! Missão cumprida com amor."*

### 6.4. Resumo Pessoal Semanal da Cuidadora

* Card permanente no ecrã da cuidadora mostrando:

  * Horas trabalhadas na semana vigente (Segunda a Domingo).

  * Saldo total a receber: $\text{Horas} \times 6,00\text{ €}$.

## 7. PAINEL DE GESTÃO (ADMIN)

Acesso restrito via perfil de administradora com navegação por abas:

1. **Dashboard Financeiro Semanal (Segunda a Domingo):**

   * **Total a Cobrar das Famílias:** Somatório de $(\text{Horas da Casa } i \times \text{Tarifa da Família } i)$.

   * **Total a Pagar às Cuidadoras:** Somatório de $(\text{Horas da Cuidadora } j \times 6,00\text{ €})$.

   * **Lucro Líquido da Gestão:** Destaque em card esmeralda com o montante líquido retido pela gestora.

2. **Monitoramento em Tempo Real:**

   * Lista dinâmica de cuidadoras com plantões ativos, residência atual e horário de início.

3. **Gerador de Mensagem para WhatsApp (1 Toque):**

   * Botão que copia para a área de transferência o relatório formatado com emojis para colar no grupo das famílias:

     * Período do fechamento.

     * Detalhamento de horas e total a regularizar por casa.

     * Este item vai ser formatado para o valor semanal.

4. **Lançamento Manual & Ajuste Retroativo:**

   * Formulário para cadastrar ou corrigir horários caso alguém tenha esquecido o smartphone ou esquecido de picar o ponto.

5. **Expansão de Equipa (Cadastro de Novas Cuidadoras):**

   * Painel para inserção de nome, PIN personalizado, valor hora e upload/link de avatar para quando o negócio admitir novas colaboradoras.

## 8. MÓDULO DE APOIO TÉCNICO & SUPORTE

* Botão fixo e discreto no rodapé da aplicação: **\[ 💬 Apoio Técnico \]**.

* Abre janela modal com opções rápidas de contato:

  * *"Esqueci-me de bater o ponto (entrada ou saída)"*

  * *"Dúvida sobre horas ou fecho de valores"*

  * *"O aplicativo deu erro no telemóvel"*

* Ao clicar no assunto, gera mensagem contextualizada de suporte contendo:

  * Nome da cuidadora autenticada.

  * Residência e status do plantão atual.

  * Descrição clara da dúvida.

* Inclui opção alternativa de e-mail de demonstração (`demo@example.com`).

## 9. MODELAGEM DE DADOS (SUPABASE / POSTGRESQL)

```
-- TABELA DE CUIDADORAS
CREATE TABLE cuidadores (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cargo VARCHAR(100) DEFAULT 'Cuidadora de Confiança',
    pin VARCHAR(4) NOT NULL DEFAULT '1234',
    valor_hora NUMERIC(6,2) NOT NULL DEFAULT 6.00,
    is_admin BOOLEAN NOT NULL DEFAULT FALSE,
    avatar_url TEXT,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

-- TABELA DE CASAS / PACIENTES
CREATE TABLE casas (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    valor_cliente NUMERIC(6,2) NOT NULL,
    icone VARCHAR(10) DEFAULT '🏡',
    ativo BOOLEAN NOT NULL DEFAULT TRUE
);

-- INSERÇÃO DAS CASAS PADRÃO
INSERT INTO casas (nome, valor_cliente, icone) VALUES 
('Casa 1 (Noite)', 6.00, '👵'),
('Casa 2 (Dia)', 6.50, '🏡'),
('Casa 3 (Turnos)', 7.50, '👴');

-- TABELA DE REGISTO DE PONTOS E PLANTÕES
CREATE TABLE pontos (
    id BIGINT PRIMARY KEY,
    cuidador_id BIGINT REFERENCES cuidadores(id) ON DELETE CASCADE,
    casa_id BIGINT REFERENCES casas(id) ON DELETE RESTRICT,
    entrada TIMESTAMP WITH TIME ZONE NOT NULL,
    saida TIMESTAMP WITH TIME ZONE,
    total_horas NUMERIC(5,2) DEFAULT 0,
    status VARCHAR(20) NOT NULL DEFAULT 'aberto', -- 'aberto' ou 'fechado'
    observacoes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

```

## 10. REQUISITOS TÉCNICOS PARA IMPLEMENTAÇÃO DO CÓDIGO

1. **Empacotamento de Fotos:** Para evitar bloqueios de CORS e falhas de protocolo `file://`, converter as fotos de perfil para strings Base64 embutidas ou referências locais estritas acompanhadas de fallback visual gracioso.

2. **Offline-First:** O app deve persistir o estado integral no `localStorage` e sincronizar silenciosamente com o Supabase quando as credenciais estiverem ativas e houver sinal de internet.

3. **Single-File Ready:** O código final pode ser entregue como um ficheiro único `index.html` contendo Tailwind CSS via CDN, scripts de áudio sintetizado, Canvas Confetti e motor de cálculo sem necessidade de compilação complexa inicial.