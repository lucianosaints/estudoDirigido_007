# 📦 PATRI-TECH: Sistema de Controle Patrimonial

> **Estudo Dirigido 007 - Etapas 0 e 1**
> Do Problema à Modelagem e Escolha de Framework

## 📄 Sobre o Projeto
O **PATRI-TECH** é uma proposta de sistema de inventário e controle patrimonial destinado à **Secretaria Municipal de Educação**. O objetivo central é modernizar a identificação, contabilização e classificação de bens públicos através do uso de tecnologia **RFID**, garantindo agilidade e precisão nas informações, substituindo processos manuais ineficientes.

## 🎯 Objetivos do Estudo
Este repositório contém a documentação técnica e analítica referente às etapas iniciais de concepção do projeto, com foco em:
* Interpretação crítica de briefing e identificação da "dor" do cliente.
* Levantamento e classificação de Requisitos (Funcionais e Não Funcionais).
* Priorização utilizando a técnica **MoSCOW**.
* Modelagem conceitual de Casos de Uso.
* Análise comparativa para escolha de Framework Backend (Django vs FastAPI).

## 🛠️ Análise Técnica e Decisões

### 1. Requisitos Principais (MoSCOW)
* **Must Have (Essencial):** Cadastrar bens, Ler etiquetas RFID, Atualizar status.
* **Should Have (Importante):** Fazer login seguro, Gerar relatórios.
* **Could Have (Desejável):** Exportar relatórios em PDF.

### 2. Atores do Sistema
* **Servidor/Funcionário:** Realiza o inventário físico e leitura de tags.
* **Gestor/Administrador:** Acessa relatórios gerenciais e auditorias.
* **Sistema RFID (Ator de Sistema):** Interface de hardware que comunica os dados das etiquetas para o backend.

### 3. Escolha do Framework
A decisão técnica para o desenvolvimento deste projeto foi documentada na seção de "Decisões Técnicas".
* **Opções Analisadas:** Django vs FastAPI.
* **Critérios:** Desempenho (I/O bound), facilidade de criação de APIs REST, curva de aprendizado e baterias inclusas (painel administrativo).

## 📂 Estrutura da Entrega
O documento principal de respostas (`Documento.md` ou `.pdf`) cobre os seguintes tópicos:

1.  **Análise do Briefing:** Definição do problema e restrições.
2.  **Raciocínio Técnico:** Diferenciação de requisitos e fluxo lógico.
3.  **Modelagem:** Casos de uso detalhados (Entrada -> Processamento -> Saída).
4.  **Síntese:** Diagrama de Casos de Uso (Esboço) e Visão do Produto.

## 🚀 Como visualizar
Consulte o arquivo `Estudo_Dirigido_Respostas.pdf` (ou .md) neste repositório para ver a análise completa e as justificativas arquiteturais.

---
*Este projeto faz parte de uma atividade acadêmica de desenvolvimento backend.*