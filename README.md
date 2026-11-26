# ARGON — Autonomous Radiometric Geiger with Online Networking

Repositório digital aberto referente ao Trabalho de Conclusão de Curso (TCC) em **Física Médica** pela **Universidade Federal do Rio Grande (FURG)**.

* **Autor:** Rodrigo Barros Paes
* **Instituição:** Universidade Federal do Rio Grande (FURG) — Instituto de Matemática, Estatística e Física (IMEF)
* **Repositório Oficial:** [github.com/rodrigopaes2k18-dot/ARGON](https://github.com/rodrigopaes2k18-dot/ARGON)

---

## Sobre o Projeto

O **ARGON** é um sistema radiométrico portátil, autônomo e de baixo custo baseado no tubo Geiger-Müller **J315** e no microcontrolador **ESP32**, projetado para ensino e pesquisa em Física das Radiações e Instrumentação Nuclear. O projeto abrange o desenvolvimento de hardware, firmware embarcado, manufatura aditiva e modelagem computacional por método de Monte Carlo (**PENELOPE / PENNUC**).

<!-- Para exibir fotos do protótipo, crie uma pasta 'imagens' na raiz do repositório e descomente as linhas abaixo:
<p align="center">
  <img src="imagens/argon_v1.png" alt="Protótipo ARGON v1.0" width="45%">
  <img src="imagens/argon_v2_tht.png" alt="Placa ARGON 2.0 THT" width="45%">
</p>
-->

### Evolução das Gerações

| Característica | ARGON (v1.0) | ARGON 2.0 (THT / SMD) |
| :--- | :--- | :--- |
| **Geração de Alta Tensão (HV)** | Módulo comercial *RadiationD v1.1* | Conversor Boost em malha fechada (MC34063A) com telemetria ADC |
| **Alimentação** | Pack Li-ion 3S ($11,1\text{ V}$) + *Soft Latch* | Célula única Li-ion 1S ($3,7\text{ V}$) com carregamento USB e *Load Sharing* |
| **Condicionamento de Pulso** | Isolamento óptico + divisor resistivo ($1000\ \mu\text{s}$ *debounce*) | Interface direta em $3,3\text{ V}$ com disparador Schmitt ($80\ \mu\text{s}$ *debounce*) |
| **Processamento e Telemetria** | Média móvel (10 min), display OLED e envio ThingSpeak | 4 telas OLED, filtro EMA, correção de tempo morto, *WiFiManager* e OTA |

---

## Estrutura do Repositório

```text
ARGON/
├── FIRMWARE/
│   ├── Firmware ARGON.txt             # Código-fonte ESP32 (ARGON v1.0)
│   └── Firmware ARGON 2.0.txt         # Código-fonte ESP32 (ARGON 2.0)
├── HARDWARE/
│   ├── Esquemático ARGON.pdf          # Estágios de condicionamento e Soft Latch (v1.0)
│   ├── RadiationD v1.1/
│   │   ├── Esquemático RadiationD v1.1.pdf
│   │   └── Netlist RadiationD v1.1.pdf
│   └── ARGON 2.0/
│       ├── BOM ARGON 2.0 SMD e THT.pdf
│       ├── THT/
│       │   ├── Esquemático ARGON 2.0 Placa 1.pdf
│       │   ├── Esquemático ARGON 2.0 Placa 2.pdf
│       │   ├── NETLIST ARGON 2.0 THT.pdf
│       │   ├── PCB 1.pdf
│       │   └── PCB 2.pdf
│       └── SMD/
│           ├── Esquemático ARGON 2.0 SMD.pdf
│           └── Netlist ARGON 2.0 SMD.pdf
├── Invólucro 3D/
│   ├── Invólucro.stl                  # Corpo principal do gabinete
│   ├── Tampa.stl                      # Tampa traseira
│   ├── Tampa da Bateria.stl           # Compartimento de acesso às células
│   └── Tampa do Display.stl           # Moldura frontal do OLED
└── PENELOPE/
    ├── J315.geo                       # Geometria quádrica validada (parede 200 mg/cm², 30 cm)
    ├── J315.in                        # Arquivo de entrada da simulação (Y-90, EABS 100 eV)
    └── Materiais/                     # Arquivos .mat (W, SnO2, Al, Inox, Ag, madeira, misturas gasosas)
