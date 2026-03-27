# Audio Signal Conditioning & Mixer Unit

Acest proiect reprezintă o soluție completă de inginerie pentru mixarea și condiționarea semnalelor audio de mare precizie. Fluxul de lucru acoperă întregul ciclu de dezvoltare a unui produs electronic: analiză matematică, simulare funcțională și proiectare hardware pentru producție.

## 📊 Parametri de Proiectare
Sistemul este optimizat pentru următoarele specificații tehnice:
- **High Impedance Input ($R_{in,min}$):** $100 M\Omega$ (asigură integritatea sursei de semnal).
- **Gain Stages:** Dual-stage amplification cu $20 dB$ și respectiv $80 dB$ (Standard NAB).
- **Output Performance:** Tensiune de ieșire nominală de $0.6 V$ cu un prag maxim de $6 V$.
- **Bandwidth:** Răspuns liniar în frecvență între $30 Hz$ și $12 kHz$.

## 🛠️ Etapele Dezvoltării
1. **Analiza Semnalului:** Calculul parametrilor de stabilitate, inclusiv **Slew Rate ($0.75 V/\mu s$)** pentru eliminarea distorsiunilor dinamice.
2. **Validare prin Simulare:** Testare computerizată (SPICE) pentru analiza răspunsului în frecvență (Diagrame Bode) și verificarea stabilității la variații de sarcină.
3. **Proiectare PCB (Finalizare):** Transpunerea schemei electrice într-un design de placă de circuit imprimat (PCB) reală, optimizată pentru asamblare și utilizare practică.

## 📂 Resurse Tehnice
- `Calcul_si_Simulare.pdf` - Documentația tehnică ce fundamentează designul.
- `/Hardware` - Schemele electrice și layout-ul final pentru execuția plăcuței PCB.
