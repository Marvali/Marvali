# Isaac Marval Hernández

<p>
  <a href="https://github.com/Marvali"><img alt="Seguir en GitHub" src="https://img.shields.io/github/followers/Marvali?label=Follow&style=social"></a>
  <a href="https://www.linkedin.com/in/isaacmarval/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-isaacmarval-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="https://marvali.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-marvali.github.io-181717?logo=githubpages&logoColor=white"></a>
  <img alt="Visitas al perfil" src="https://komarev.com/ghpvc/?username=Marvali&label=Profile%20Hits&color=brightgreen">
</p>

```nasm
; presentacion.asm  -  x86-64, Linux
; nasm -f elf64 presentacion.asm && ld presentacion.o -o isaac && ./isaac

section .data
    hola    db  "Hola, soy Isaac Marval Hernández.", 10
            db  "Ingeniero de sistemas de información.", 10
            db  "Ciberseguridad (TPRM) en Deloitte.", 10
    largo   equ $ - hola

section .text
    global _start

_start:
    mov     rax, 1              ; sys_write
    mov     rdi, 1              ; stdout
    lea     rsi, [rel hola]     ; el mensaje
    mov     rdx, largo          ; cuántos bytes
    syscall

    mov     rax, 60             ; sys_exit
    xor     edi, edi            ; código 0: todo bien
    syscall
```

```console
$ ./isaac
Hola, soy Isaac Marval Hernández.
Ingeniero de sistemas de información.
Ciberseguridad (TPRM) en Deloitte.
```

<img src="arranque.svg" width="100%" alt="Marval OS: la pantalla se enciende, arranca el sistema, muestra la ficha de Isaac (ciberseguridad TPRM en Deloitte, lenguajes, proyecto SIADCI y contacto), arranca sus ocho proyectos como servicios y se apaga.">

## Repositorios

```json
[
  { "repo": "RAG-LLM-",                      "qué": "RAG sobre el reglamento técnico FIA 2026 con un LLM local", "stack": ["Python", "FAISS", "LM Studio"] },
  { "repo": "criptografia",                  "qué": "cifrado híbrido educativo con Kyber-512 (ML-KEM)",        "stack": ["Python", "pqcrypto"] },
  { "repo": "Vision-Artificial-isaac-diego",  "qué": "ACF frente a YOLOv4 y seguimiento con Kalman",            "stack": ["MATLAB", "YOLOv4"] },
  { "repo": "Trabajos-Softcomp-duoq",        "qué": "Coral Reef Optimization para parques eólicos",           "stack": ["Python", "Numba"] },
  { "repo": "Base-de-datos",                 "qué": "PostgreSQL con triggers de auditoría y cuatro roles",     "stack": ["SQL", "PL/pgSQL"] },
  { "repo": "PL1Paradigmas",                 "qué": "fábrica de galletas con hilos Java y un cliente RMI",     "stack": ["Java", "Swing", "RMI"] },
  { "repo": "Recetas-paginasweb-frontYBack", "qué": "red social para compartir recetas",                       "stack": ["JavaScript", "PostgreSQL"] },
  { "repo": "simulador-prestamo-frances-2026", "qué": "amortización francesa y coste efectivo",                "stack": ["Python"] }
]
```

[RAG-LLM-](https://github.com/Marvali/RAG-LLM-) · [criptografia](https://github.com/Marvali/criptografia) · [Vision-Artificial](https://github.com/Marvali/Vision-Artificial-isaac-diego) · [Softcomp](https://github.com/Marvali/Trabajos-Softcomp-duoq) · [Base-de-datos](https://github.com/Marvali/Base-de-datos) · [PL1Paradigmas](https://github.com/Marvali/PL1Paradigmas) · [Recetas](https://github.com/Marvali/Recetas-paginasweb-frontYBack) · [Simulador de préstamo](https://github.com/Marvali/simulador-prestamo-frances-2026)
