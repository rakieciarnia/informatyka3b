# Sprawdzian 3 (Poprawa) – Tablice i funkcje

Możesz używać swoich programów napisanych na poprzednich lekcjach i prezentacji. Nie korzystaj z internetu i telefonu - przyłapanie skutkuje natychmiastową oceną niedostateczną bez możliwości poprawy.
Zgłoś się po skończeniu pracy w celu uzyskania dalszych instrukcji.

---

### Zadanie
Napisz program, który obliczy i wyświetli **sumę elementów leżących na głównej przekątnej** oraz **sumę elementów leżących na drugiej przekątnej** tablicy dwuwymiarowej o wymiarach $4 \times 4$, a następnie wskaże, która z tych sum jest większa (lub czy są równe).

- **Główna przekątna** biegnie od lewego górnego rogu do prawego dolnego rogu.
- **Druga przekątna** biegnie od prawego górnego rogu do lewego dolnego rogu.

**Przykład:**
```text
   Główna przekątna             Druga przekątna
  [1]  5   3   8               1   5   3  [8]
   5  [2]  0   4               5   2  [0]  4
   3   0  [7]  9               3  [0]  7   9
   8   4   9  [6]             [8]  4   9   6

  Suma głównej: 1 + 2 + 7 + 6 = 16
  Suma drugiej: 8 + 0 + 0 + 8 = 16
  Wynik: Sumy na obu przekątnych są równe.
