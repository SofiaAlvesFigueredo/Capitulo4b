# 🌹 App Rosa

Um aplicativo Android simples e interativo desenvolvido em **Kotlin** que permite aos usuários acumular rosas virtuais com um simples toque na tela. Ideal para demonstrar conceitos básicos de **View Binding**, manipulação de UI e eventos de clique no Android.

## ✨ Funcionalidades

- **Acumulador de Rosas**: Toque no botão "Dar rosa" para adicionar emojis de rosas (🌹) à tela.
- **Interface Personalizada**: Design com fonte customizada (`verandah`), cores temáticas e layout responsivo usando `ConstraintLayout`.
- **Edge-to-Edge**: Suporte a exibição de borda a borda para uma experiência imersiva em dispositivos modernos.
- **View Binding**: Implementação segura e eficiente para manipulação de views sem `findViewById`.

## 🛠️ Tecnologias Utilizadas

- **Linguagem**: Kotlin
- **UI Toolkit**: XML / ViewBinding
- **Arquitetura**: Activity (Padrão MVC básico)
- **Dependências Principais**:
  - `androidx.core.ktx`
  - `androidx.appcompat`
  - `com.google.android.material`
  - `androidx.constraintlayout`

## 📋 Pré-requisitos

- **Android Studio**: Versão mais recente recomendada (Giraffe, Hedgehog ou superior).
- **JDK**: Versão 11 ou superior configurada no projeto.
- **SDK**:
  - `minSdk`: 24
  - `targetSdk`: 36 (ou conforme configurado no seu `build.gradle`)

## 🚀 Como Configurar e Rodar

Siga os passos abaixo para clonar e executar o projeto em sua máquina local:

### 1. Clonar o Repositório
```bash
git clone https://github.com/seu-usuario/rosa-app.git
cd rosa-app   
