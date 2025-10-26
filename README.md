# Aplicação Simples - Navigation Component

Demonstração mínima do **Navigation Component**, **Bottom Navigation**, **Fragments**, **Navigation Controller** e **SafeArgs**.

## 📱 Funcionalidades

- Bottom Navigation com 2 abas
- 2 Fragments (Home e Perfil)
- Navigation Component configurado
- SafeArgs ativo

## 🏗️ Estrutura

**2 Fragments:**
- 🏠 HomeFragment - Tela inicial
- 👤 ProfileFragment - Tela do usuário

## 🚀 Como Funciona

### Bottom Navigation
A navegação é feita através do Bottom Navigation na parte inferior da tela.

### Navigation Graph
O arquivo `nav_graph.xml` define os fragments:
```xml
- HomeFragment (start destination)
- ProfileFragment (Usuário)
```

### MainActivity
```kotlin
val navHostFragment = supportFragmentManager
    .findFragmentById(R.id.nav_host_fragment) as NavHostFragment
val navController = navHostFragment.navController

val bottomNavigation = findViewById<BottomNavigationView>(R.id.bottom_navigation)
bottomNavigation.setupWithNavController(navController)
```

## 📦 Dependências

- Navigation Component
- SafeArgs
- Fragment KTX

## 🛠️ Build

```bash
./gradlew build
```

Pronto e funcionando! 🎉


