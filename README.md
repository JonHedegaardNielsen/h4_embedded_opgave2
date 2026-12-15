# Dokumentation – Opgave 2

For at bruge UART1 har jeg lavet to nye funktioner: `uart1_init` og `uart1_putchar`.

Forskellen på funktionerne til UART0 og UART1 er, at de bruger forskellige registre. Jeg bruger input fra UART0 og skriver outputtet til både UART0 og UART1.

I funktionen `setupTimer` returnerer vi en pointer til en struct, der indeholder den forløbne tid og et flag, som angiver, om timeren er udløbet.

Når timeren udløber, skriver vi tiden ud og nulstiller flaget.
