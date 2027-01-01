# Yousef Alanazi

**Computer Engineer · Digital Design & Embedded Systems**  
University of Tabuk, 2026 · Saudi Arabia

I work on the boundary between processor design and firmware. I’m especially interested in RTL design, FPGA development and ASIC verification.

## [RISC-V Edge AI](https://github.com/engYSF/catdog-riscv-edge-ai)

For my graduation project, I tested whether a fixed-point CNN accelerator could speed up image classification while preserving the predictions of a bare-metal C implementation. I ran both paths in Renode on the same 500 grayscale images.

| Inference path | Simulated time per image |
| :--- | ---: |
| RISC-V firmware alone | 115.83 ms |
| Firmware with accelerator model | 8.51 ms |

**13.6× simulated speedup** with matching predictions on all 500 images. Both paths achieved 73.6% classification accuracy.

[Explore the project](https://github.com/riscv-edge-ai/catdog-riscv-edge-ai) · [Browse the network lab](https://github.com/engYSF/Network)

## Engineering toolkit

- **Digital design** — Verilog, RISC-V, fixed-point arithmetic
- **Embedded systems** — C, memory-mapped I/O, UART, Renode
- **Model development** — Python, PyTorch, Q8.8 quantization

I’m open to engineering roles across Saudi Arabia.
