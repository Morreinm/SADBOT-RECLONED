# SADBOT-RECLONE**

**Repostando essa tool porque nao aceito que ela tenha sumido :)**

## Auditoria defensiva de porta ADB (5555)

O script abaixo verifica se hosts **autorizados por você** estão com a porta TCP 5555 exposta.

Arquivo: `/home/runner/work/SADBOT-RECLONED/SADBOT-RECLONED/SADBOT/adb_port_audit.py`

### Entrada suportada
- `.txt`: um host/IP por linha
- `.csv`: coluna `host` (ou primeira coluna)
- `.json`: lista de hosts ou `{ "hosts": [...] }`

### Exemplo de uso
```bash
python3 /home/runner/work/SADBOT-RECLONED/SADBOT-RECLONED/SADBOT/adb_port_audit.py \
  --input /home/runner/work/SADBOT-RECLONED/SADBOT-RECLONED/hosts.txt \
  --output /home/runner/work/SADBOT-RECLONED/SADBOT-RECLONED/resultado.json
```

### Saída
- Mostra resumo no terminal
- Pode salvar relatório em `.json` ou `.csv`
