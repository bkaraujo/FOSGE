# FOSGE - Game Engine

## Propósito do Projeto

FOSGE é um **motor de jogos (game engine)** desenvolvido em Java, projetado para criar aplicações gráficas interativas e jogos 2D/3D. O projeto utiliza tecnologias modernas e robustas para fornecer uma plataforma completa de desenvolvimento de jogos.

## Características Principais

### Arquitetura
- **Sistema ECS (Entity Component System)**: Arquitetura moderna baseada em entidades e componentes para organização flexível de objetos do jogo
- **Programação Orientada a Aspectos**: Utiliza AspectJ para cross-cutting concerns
- **Multithreading**: Suporte para renderização e lógica em threads separadas
- **Sistema de Mensagens**: MessageBus para comunicação entre componentes

### Tecnologias Utilizadas

#### Renderização e Gráficos
- **LWJGL (Lightweight Java Game Library)**: Biblioteca principal para acesso a APIs nativas
- **OpenGL**: Renderização gráfica 3D/2D
- **GLFW**: Gerenciamento de janelas e entrada de usuário
- **STB Image**: Carregamento de texturas e imagens
- **Assimp**: Importação de modelos 3D
- **JOML**: Biblioteca de matemática para jogos (Java OpenGL Math Library)

#### Áudio
- **OpenAL**: Sistema de áudio 3D posicional

#### Física
- Componentes para corpos rígidos (RigidBody) e corpos suaves (SoftBody)

#### Editor
- **Swing + FlatLaf**: Interface gráfica moderna para o editor de projetos
- **JGit**: Integração com controle de versão Git

### Componentes do Sistema

1. **fosge-engine**: Motor principal do jogo com todos os sistemas core
   - Sistema de renderização
   - Sistema de física
   - Sistema de áudio
   - Sistema de entrada (teclado e mouse)
   - Sistema de cenas
   - Editor integrado

2. **fosge-aa-parent**: Configuração Maven compartilhada
   - Suporte multiplataforma (Linux, macOS, Windows)
   - Suporte para arquiteturas AMD64 e ARM64

3. **fosge-aa-packager**: Empacotamento e distribuição

4. **fosge-zz-sandbox-pong**: Aplicação de exemplo (jogo Pong)
   - Demonstra o uso do ECS
   - Exemplo de componentes de comportamento
   - Configuração via YAML

## Arquitetura de Software

### Padrões Arquiteturais

O projeto segue princípios arquiteturais rigorosos testados via ArchUnit:

- **Facade Pattern**: Classes utilitárias como `ECS`, `Logger`, `Input` são facades abstratas com construtores privados
- **State Pattern**: Gerenciamento de estado através de anotações `@State`
- **Factory Pattern**: Criação de componentes via `ComponentFactory`
- **Specification Pattern**: Uso de records para especificações

### Organização de Pacotes

```
br.fosge
├── commons/          # Utilitários compartilhados (Logger, Time, Memory, etc.)
├── engine/           # APIs públicas do motor
│   ├── ecs/         # Entity Component System
│   ├── audio/       # Sistema de áudio
│   ├── physics/     # Sistema de física
│   ├── input/       # Sistema de entrada
│   └── renderer/    # Sistema de renderização
├── runtime/          # Implementações concretas
│   ├── platform/    # Bindings nativos (GLFW, OpenGL, OpenAL)
│   ├── ecs/         # Implementação do ECS
│   └── renderer/    # Implementação do renderizador
└── editor/          # Editor de projetos
```

## Consultor Arquitetural

**Desenvolvedor Principal e Arquiteto:**
- **Nome**: Bruno da Silva Perez Araujo
- **Email**: bkraujo@outlook.com
- **Função**: Desenvolvedor principal e responsável pelas decisões arquiteturais do projeto

## Configuração e Uso

### Requisitos
- Java 21 ou superior
- Maven 3.x
- Sistema operacional: Linux, macOS ou Windows
- Arquitetura: AMD64 ou ARM64

### Executando o Projeto

```bash
# Compilar o projeto
mvn clean compile

# Executar o editor
mvn exec:java -Peditor

# Executar uma aplicação
java -jar fosge.jar <caminho-para-application.yml>
```

### Criando um Jogo

Os jogos são configurados através de arquivos YAML (`application.yml`) que definem:
- Configurações da janela
- Cenas e câmeras
- Atores (entidades) e seus componentes
- Shaders e recursos gráficos
- Configurações de áudio

Ver `fosge-zz-sandbox-pong/application.yml` para um exemplo completo.

## Estado do Projeto

O projeto está em desenvolvimento ativo com foco em:
- Sistema de renderização com threading otimizado
- Sistema de física
- Editor visual de cenas
- Ferramentas de desenvolvimento

## Versão Atual

**v1.0.0** (em desenvolvimento)
