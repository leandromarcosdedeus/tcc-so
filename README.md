MagmusKernel: Um Mini-SO Bare-Metal em Rust
Visão Geral
Este projeto consiste no desenvolvimento de um Núcleo de Sistema Operacional (Kernel) de 64 bits, construído do zero utilizando a linguagem Rust. O objetivo é explorar as camadas mais baixas da computação, desde o processo de boot até a gestão de memória e multitarefa, eliminando qualquer dependência de sistemas operacionais existentes (no_std).

Este projeto é fruto de um estudo profundo baseado nas teorias de Andrew Tanenbaum e nas práticas modernas de segurança de memória propostas pelo ecossistema Rust.

Objetivos do Projeto
O propósito principal é acadêmico e técnico, focado em:

Abstração de Hardware: Implementar drivers básicos para periféricos (VGA, Teclado, Serial).

Segurança de Memória: Demonstrar como o sistema de ownership do Rust previne erros comuns em kernels C, como buffer overflows e null pointers.

Gestão de Recursos: Implementar um gerenciador de memória (Paging) e um escalonador de processos (Scheduler).

Ambiente Isolado: Criar um binário capaz de dar boot via QEMU ou hardware real através de uma imagem ISO.

Stack Técnica
Linguagem: Rust 

Arquitetura Alvo: x86_64

Bootloader: bootloader crate

Emulação: QEMU

Principais Conceitos: no_std, Panic Handlers, VGA Buffer, GDT/IDT, Paging.

Referências Teóricas
Modern Operating Systems - Andrew S. Tanenbaum.

Writing an OS in Rust - Philipp Oppermann.

