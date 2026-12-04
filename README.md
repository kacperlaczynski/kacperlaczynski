<div align="center">
  <img src="./banner.svg" alt="Kacper Łączyński Banner" width="100%" />
</div>

<br />

<div align="center">
  <p>
    Student matematyki finansowej i <strong>Pricing Intern w ERGO Hestia</strong>.<br />
    Modelowanie ryzyka rynkowego, procesy stochastyczne, analityka predykcyjna oraz materiały dydaktyczne w LaTeX.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=38bdf8" alt="Python" />
    <img src="https://img.shields.io/badge/R-1e293b?style=flat-square&logo=r&logoColor=38bdf8" alt="R" />
    <img src="https://img.shields.io/badge/SAS-1e293b?style=flat-square&logoColor=38bdf8" alt="SAS" />
    <img src="https://img.shields.io/badge/SQL-1e293b?style=flat-square&logo=postgresql&logoColor=38bdf8" alt="SQL" />
    <img src="https://img.shields.io/badge/LaTeX-1e293b?style=flat-square&logo=latex&logoColor=38bdf8" alt="LaTeX" />
    <img src="https://img.shields.io/badge/Excel-1e293b?style=flat-square&logoColor=38bdf8" alt="Excel" />
  </p>
  
  <p>
    <a href="https://www.linkedin.com/in/kacper-laczynski" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Zobacz%20profil-0284c7?style=for-the-badge&logo=linkedin&logoColor=38bdf8&labelColor=0f172a" height="36" alt="LinkedIn" /></a>
    &nbsp;&nbsp;
    <a href="https://mail.google.com/mail/?view=cm&fs=1&to=laczynski2000@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Email-Napisz%20do%20mnie-0284c7?style=for-the-badge&logo=gmail&logoColor=38bdf8&labelColor=0f172a" height="36" alt="Email" /></a>
  </p>
  
</div>

---

### Quantitative Finance, Risk & Data Science

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>1. Analiza Stóp Zwrotu i Ryzyko Systemowe</h4>
      <p><b>Sektor Bankowy</b> · <a href="https://github.com/kacperlaczynski/NAZWA_REPO_PORTFOLIO/blob/main/Zadanie1.ipynb"><code>Zadanie1.ipynb</code></a></p>
      <p>Pobieranie danych giełdowych przez API (<code>yfinance</code>), logarytmiczne stopy zwrotu, detekcja grubych ogonów oraz macierz korelacji Pearsona dla sektora bankowego.</p>
      <p><kbd>Python</kbd> <kbd>yfinance</kbd> <kbd>Risk</kbd></p>
    </td>
    <td width="50%" valign="top">
      <h4>2. Szacowanie Value at Risk (VaR)</h4>
      <p><b>Ryzyko Portfelowe</b> · <a href="https://github.com/kacperlaczynski/NAZWA_REPO_PORTFOLIO/blob/main/Zadanie2.ipynb"><code>Zadanie2.ipynb</code></a></p>
      <p>Wycena potencjalnych strat dwóch wariantów portfeli dla poziomów ufności 95% i 99%. Porównanie VaR historycznego i parametrycznego wraz z analizą wpływu hossy.</p>
      <p><kbd>Python</kbd> <kbd>Statystyka</kbd> <kbd>VaR</kbd></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. Wycena Opcji i „Greki”</h4>
      <p><b>Black-Scholes vs Monte Carlo</b> · <a href="https://github.com/kacperlaczynski/NAZWA_REPO_PORTFOLIO/blob/main/Zadanie3.ipynb"><code>Zadanie3.ipynb</code></a></p>
      <p>Implementacja analitycznego modelu Blacka-Scholesa i symulacji Monte Carlo (GBM na 50 tys. ścieżek). Wyznaczenie i interpretacja Greków dla strategii Delta Hedging.</p>
      <p><kbd>Python</kbd> <kbd>NumPy</kbd> <kbd>Derivatives</kbd></p>
    </td>
    <td width="50%" valign="top">
      <h4>4. Detekcja Ryzyka Udaru vs Koszty NFZ</h4>
      <p><b>Data Science &amp; ML</b> · <a href="https://github.com/kacperlaczynski/NAZWA_REPO_PORTFOLIO/blob/main/UDAR_PROJEKT.pdf"><code>UDAR_PROJEKT.pdf</code></a></p>
      <p>Model ML optymalizujący asymetryczne koszty medyczne. Inżynieria cech (eliminacja VIF), Cost-Complexity Pruning i walidacja Bootstrap z maksymalizacją czułości.</p>
      <p><kbd>Python</kbd> <kbd>scikit-learn</kbd> <kbd>ML</kbd></p>
    </td>
  </tr>
</table>

<details>
  <summary><b>Case Study: Detekcja Ryzyka Udaru — kluczowe wyniki i metodologia</b></summary>
  <br />
  <div align="center">
    <table width="100%">
      <tr>
        <td align="center" width="33%">
          <h3>150 000 PLN</h3>
          <sub>Koszt przeoczenia pacjenta<br />(rehabilitacja i renta)</sub>
        </td>
        <td align="center" width="33%">
          <h3>2 000 PLN</h3>
          <sub>Koszt badania prewencyjnego<br />(rezonans magnetyczny)</sub>
        </td>
        <td align="center" width="33%">
          <h3>&gt; 97%</h3>
          <sub>Czułość modelu przy<br />optymalnym progu odcięcia</sub>
        </td>
      </tr>
    </table>
  </div>
  <br />
  <ul>
    <li><b>Inżynieria cech i VIF:</b> Zmienne interakcyjne (np. <code>age_sq</code>, <code>age_gluc</code>) oraz filtracja współliniowości (usunięcie cech z VIF &gt; 10) zapobiegająca osobliwości macierzy.</li>
    <li><b>Cost-Complexity Pruning (CCP):</b> Dobór złożoności drzew decyzyjnych pod stabilność diagnostyczną (maksymalizacja AUC) zamiast ogólnego <i>Accuracy</i>.</li>
    <li><b>Optymalizacja progu decyzyjnego:</b> <i>Grid Search</i> dla progów 1%–99% minimalizujący łączny koszt biznesowo-medyczny (optymalny próg ok. 8,9%).</li>
    <li><b>Walidacja Bootstrap:</b> 1000 iteracji losowania ze zwracaniem i wyznaczenie 95% przedziałów ufności dla metryk modelu.</li>
  </ul>
</details>

---

### Materiały Dydaktyczne i Korepetycje z Matematyki

<table width="100%">
  <tr>
    <td width="100%" valign="top">
      <h4><a href="https://github.com/kacperlaczynski/Korepetycje_Matematyka_KL">Korepetycje_Matematyka_KL</a></h4>
      <p>Autorskie kompendia maturalne (poziom podstawowy i rozszerzony zgodny z wymaganiami CKE), opracowania wybranych działów, zadania z rozwiązaniami krok po kroku oraz wizualizacje wykresów przygotowane w <b>LaTeX / PGFPlots</b> i udostępniane w formacie PDF.</p>
      <p><kbd>LaTeX</kbd> <kbd>PGFPlots</kbd> <kbd>TikZ</kbd> <kbd>PDF</kbd></p>
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>
    Copyright © 2026 Kacper Łączyński · Kod oraz analizy udostępnione wyłącznie w celach poglądowych i edukacyjnych.
  </sub>
</div>
