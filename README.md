# Geração Automática de Testes com LLMs: Uma Avaliação Empírica

Este repositório contém o projeto de avaliação empírica da capacidade de geração automática de testes por Modelos de Linguagem de Grande Escala (LLMs). O trabalho foi desenvolvido no contexto da disciplina de **Testes de Software** do **Centro de Informática da Universidade Federal de Pernambuco (CIn/UFPE)**.

O estudo avalia a viabilidade, robustez e eficácia de três modelos locais executados via Ollama ao gerar suítes de testes para problemas de programação.

---

## 📋 Autores
* Heitor Barros
* Guilherme Rigaud
* Kleberson Araújo
* João Barros
* João Motta

---

## 🔍 Visão Geral do Projeto

A geração automatizada de testes com inteligência artificial tem um grande potencial para acelerar o desenvolvimento de software e auxiliar na educação. No entanto, garantir que as suítes de teste geradas sejam semanticamente corretas, compatíveis com os executores (como `pytest`) e livres de intermitência (*flakiness*) exige uma validação rigorosa.

Este projeto propõe e implementa um **pipeline de validação em 4 fases** para submeter testes gerados por LLMs a um funil de filtragem progressiva.

### Modelos Avaliados (Locais via Ollama)
1. **CodeLlama-7B-Instruct** (Meta) - Utilizado como baseline de referência.
2. **DeepSeek-Coder-V2-Lite** (DeepSeek) - Modelo baseado em Mixture-of-Experts (MoE) focado em raciocínio de código.
3. **Qwen2.5-Coder-7B-Instruct** (Alibaba Cloud) - Modelo principal avaliado na completação e geração de código.

### Benchmarks Utilizados
* **HumanEval (OpenAI):** 164 problemas de algoritmos com assinaturas explícitas e docstrings.
* **LeetCode Dataset:** Amostra estratificada e reprodutível de 1.000 problemas (40% fáceis, 40% médios, 20% difíceis) obtidos do Hugging Face.

---

## ⚙️ O Pipeline de Validação (Funil)

Cada script de teste gerado pelos modelos passa pelas seguintes etapas consecutivas:

```mermaid
graph TD
    A[Teste Gerado pelo LLM] --> B(1. Validação de Sintaxe: ast.parse)
    B -- Falha --> REJ_S[REJEITADO_SINTAXE]
    B -- Sucesso --> C(2. Verificação de Gabarito)
    C -- Ausente --> REJ_G[SEM_GABARITO]
    C -- Presente --> D(3. Coleta pelo pytest: --collect-only)
    D -- 0 testes coletados --> REJ_C[REJEITADO_COLETA]
    D -- Sucesso --> E(4. Verificação de Falso Positivo: Executar contra Oráculo)
    E -- Falha --> REJ_FP[REJEITADO_FALSO_POSITIVO]
    E -- Sucesso --> F(5. Verificação de Flakiness: 10 execuções)
    F -- Intermitente --> REJ_FL[REJEITADO_FLAKY]
    F -- Estável --> G[VALIDADO]
```

1. **Verificação de Sintaxe:** Análise estática com `ast.parse`.
2. **Verificação de Gabarito:** Garantia de que há uma solução de referência (oráculo).
3. **Coleta pelo pytest:** Descoberta automática de testes (`--collect-only`).
4. **Verificação de Falso Positivo:** Execução dos testes contra a solução de referência correta.
5. **Verificação de Flakiness:** Execução repetida (10 vezes) para detectar testes intermitentes.
6. **Validação Final:** Apenas os testes aprovados em todas as etapas recebem o status **VALIDADO**.

---

## 📊 Principais Resultados

### HumanEval
Nenhum dos três modelos locais conseguiu gerar sequer um teste aprovado em todas as etapas de validação:
* **Taxa de Sintaxe OK:** ~99.4% (163/164 problemas)
* **Taxa de Coleta OK:** 0% (todos os modelos)
* **Causa Raiz:** Mesmo com prompts instruindo o uso de `pytest`, os modelos geraram estruturas baseadas na biblioteca padrão `unittest` (classes que herdam de `TestCase`), que o executor de teste do pipeline não coletou devido a divergências na convenção de nomenclatura esperada pelo executor (`def test_*`).

### LeetCode
No LeetCode, o pipeline obteve resultados discretos, porém válidos:

| Modelo | Total Gerado | Sintaxe OK | Coleta OK | Falso Positivo | Flaky | Validados (% Final) | Média de Testes/Arquivo |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CodeLlama-7B** | 977 | 977 | 134 | 897 | 0 | **80 (8,2%)** | 2,63 |
| **DeepSeek-Coder** | 922 | 922 | 172 | 852 | 1 | **69 (7,5%)** | 7,62 |
| **Qwen2.5-Coder** | 918 | 918 | 46 | 910 | 0 | **8 (0,9%)** | 5,37 |

### Principais Conclusões
* **Sintaxe não reflete Usabilidade:** Embora a sintaxe correta atinja quase 100%, menos de 10% dos testes são efetivamente utilizáveis.
* **Alta Taxa de Falsos Positivos:** O principal gargalo reside na geração de valores esperados incorretos (*hardcoded*) pelos modelos e em problemas na instanciação da classe `Solution()`.
* **Robustez Alta nos Aprovados:** Uma vez que os testes passam pelo crivo de falso positivo, a incidência de *flakiness* é quase nula (pass rate médio de 1,0 para CodeLlama e Qwen).

---

## 🚀 Trabalhos Futuros

O pipeline encontra-se em constante evolução. Para a **Fase 4**, os seguintes objetivos estão traçados:
* Executar a análise de cobertura de linhas e ramos dos testes validados.
* Realizar testes de mutação (*mutation testing*) para verificar a força de detecção de erros das suítes de testes geradas.
* Refatoração mais cirúrgica de prompts e implementação de pós-processamento automatizado para corrigir erros de formato das LLMs.

---

*Para mais detalhes sobre a fundamentação teórica, desenho experimental e análise completa, consulte o artigo [Artigo_Testes_de_Software_Grupo_9.pdf](file:///c:/Users/vtexl/llm-quality-in-test-gen/Artigo_Testes_de_Software_Grupo_9.pdf).*
