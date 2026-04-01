---
name: github-git
description: "Interage com o GitHub usando comandos `git` puros (add, commit, push, pull). Útil quando a CLI `gh` não está disponível."
user-invocable: true
metadata: {"openclaw": {"emoji": "🐙", "always": false}}
---

# 🐙 Skill: Git/GitHub (Raw)

Esta skill permite que você gerencie o controle de versão do projeto usando comandos Git
puros. Use-a para salvar progresso, sincronizar com o GitHub e manter o histórico de alterações.

## 📝 COMANDOS BÁSICOS

### 1. Verificar Status
Sempre verifique o que mudou antes de fazer qualquer coisa:
```bash
git status
```

### 2. Adicionar Arquivos
Adicione arquivos específicos ou tudo:
```bash
git add .
```

### 3. Fazer Commit
Crie uma mensagem descritiva em português:
```bash
git commit -m "feat: adiciona nova skill pnl-vendas"
```

### 4. Sincronizar (Push)
Envie as alterações para o repositório remoto:
```bash
git push origin main
```

---

## 🔧 CONFIGURAÇÃO INICIAL (Se necessário)

Se o repositório remoto ainda não estiver configurado:
```bash
git remote add origin [URL_DO_REPOSITORIO]
```

Se o nome da branch não for `main`:
```bash
git branch -M main
```

---

## 🛡️ MELHORES PRÁTICAS

1. **Mensagens Claras:** Siga o padrão Conventional Commits (ex: `feat:`, `fix:`, `docs:`)
2. **Atomic Commits:** Faça commits pequenos e focados em uma única mudança.
3. **Puxe antes de Empurrar:** Sempre execute `git pull origin main` antes de fazer o push para evitar conflitos.
