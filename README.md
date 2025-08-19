# Instruções para Programação da FPGA Lattice ECP5

Este repositório contém um exemplo para programar a FPGA **Lattice ECP5** usando o **CMSIS-DAP**. Abaixo estão as instruções detalhadas sobre como utilizar os comandos para enviar o bitstream para a placa.

## Requisitos

- **ecpdap**: Ferramenta para interagir com a FPGA via CMSIS-DAP.
- **CMSIS-DAP**: Um adaptador de depuração e programação.
- **Lattice ECP5 FPGA**: FPGA que será programado.
- **Lattice Diamond**: IDE de desenvolvimento e ferramentas necessárias para trabalhar com a FPGA.

## Comandos Executados

### 1. Verificando as Placas Conectadas

Primeiro, verifique se o adaptador **CMSIS-DAP** está conectado corretamente.

```bash
ecpdap probes
```

- Saída esperada:
```bash
Found 1 CMSIS-DAP probe:
  0d28:0204:07000001002300264e0000074e574e32a5a5a5a597969908 DAPLink CMSIS-DAP
```

Isso confirma que o adaptador está sendo detectado corretamente.

### 2. Escaneando a Cadeia JTAG
Em seguida, escaneie a cadeia JTAG para detectar o dispositivo FPGA:

```bash
ecpdap scan
```
- Saída esperada:

```bash
Detected JTAG chain, closest to TDO first:
 - 0: 0x41112043 (Lattice Semi.) [IR length: 8] [LFE5U-45]
```

Isso indica que a FPGA Lattice ECP5 foi detectada corretamente, e o dispositivo JTAG foi identificado com o código 0x41112043.

### 3. Programando a FPGA
Por fim, para programar a FPGA com o bitstream, execute o comando a seguir, especificando a frequência de operação do JTAG e o caminho para o arquivo .bit:

```bash
ecpdap program --freq 5000 ./impl1/ecp5u_FPGA_BlinkLed_impl1.bit
```

- Saída esperada:

```bash
Programming [━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━] 1008.44 KiB/1008.44 KiB (25.44 KiB/s; 00:00:00)
Finished in 39.72s
```

Esse comando irá carregar o arquivo ecp5u_FPGA_BlinkLed_impl1.bit para a FPGA. O processo de programação será concluído quando o arquivo for completamente transferido.

## Conclusão
Após executar esses comandos, sua FPGA Lattice ECP5 estará programada com o bitstream especificado. Se houver algum erro, verifique a conexão do adaptador CMSIS-DAP e a configuração do dispositivo JTAG.