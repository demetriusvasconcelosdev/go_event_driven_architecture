# Eventos em Go

<!-- fluxo -->
## Exemplo de execução

Com Go 1.26.4 ou compatível, execute `go run .` para ver o exemplo de fatiamento de uma lista. Execute `go test -v ./pkg/...` para exercitar o despachante de eventos.

O despachante associa manipuladores ao nome do evento. Registrar a mesma instância duas vezes para o mesmo nome retorna erro. O envio inicia uma goroutine por manipulador e aguarda o término de todas. A remoção atua sobre uma associação e `Clear` limpa o registro completo.

![Saída do exemplo e testes do despachante](docs/fluxo/1.png)
<!-- /fluxo -->
