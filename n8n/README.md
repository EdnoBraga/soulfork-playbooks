# Workflows do n8n

Export de todo workflow que roda em produção, antes e depois de qualquer edição.

## Por que isso existe

A regra do agente de Automação diz que nenhuma mudança entra em produção de cliente sem versão anterior salva. Sem este diretório, essa regra é só texto: se um workflow quebrar no cliente, não tem para onde voltar.

## Padrão de nome

```
<cliente>/<nome-do-workflow>/<AAAA-MM-DD-HHMM>.json
```

Um arquivo por versão. **Nunca sobrescrever** — o valor está justamente em ter o anterior.

## Antes de editar workflow ativo

1. Exportar o estado atual e commitar
2. Fazer a alteração
3. Exportar de novo e commitar
4. Se quebrar, restaurar o penúltimo arquivo

## O que nunca entra aqui

Credencial, token, chave de API, senha.

O export do n8n pode carregar credencial embutida dependendo de como for feito. Conferir antes de commitar, sempre. Credencial vive em cofre; o workflow referencia por apelido.
