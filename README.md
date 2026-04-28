# Sistema de Gestão de Sequenciamento PCM - VBA Industrial

Este projeto automatiza o planejamento e controle de manutenção (PCM) para processos industriais, transformando uma planilha de cálculos complexos em uma aplicação interativa e segura. 

Desenvolvido para otimizar o dia a dia no chão de fábrica, o sistema foca na precisão dos tempos de setup e na facilidade de uso para o operador.

## 🚀 Funcionalidades Principais
- **Cálculo de Setup Automatizado**: Analisa a troca entre produtos considerando variáveis como Silos, Matrizes e Roscas.
- **Regras de Negócio Inteligentes**: Aplica gatilhos automáticos para limpezas adicionais (Side Feeders) baseados na configuração técnica dos itens.
- **Interface de Software (UI)**: Oculta o ambiente Excel, operando através de formulários personalizados (UserForms) para uma experiência de usuário limpa e profissional.
- **Relatórios Detalhados**: Gera um checklist técnico instantâneo com marcos temporais (Início de Setup, Start de Produção, Término de Ordem).

## 🛡️ Foco em Cibersegurança
Como estudante de Cibersegurança, apliquei princípios de proteção de dados no projeto:
- **Autenticação de Administrador**: Área de configuração de tempos e dados protegida por senha.
- **Mascaramento de Credenciais**: Implementação de formulário de login com `PasswordChar` (*) para evitar a exposição de senhas na tela.
- **Controle de Acesso**: Separação clara entre o perfil de Operador (consultas) e Administrador (edição de parâmetros).

## 🛠️ Tecnologias Utilizadas
- **VBA (Visual Basic for Applications)**
- **Excel UserForms & Objects**
- **Lógica de Programação voltada a Processos Industriais**

---
Desenvolvido por **Igor Mota**.
