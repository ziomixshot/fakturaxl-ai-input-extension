(async function fillCostInvoiceData() {
    // === KONFIGURACJA DANYCH ===
    const testData = {
        numer: "FV/KOSZT/" + Math.floor(Math.random() * 1000) + "/2025",
        
        // ZMIANA: Sztywne daty
        data_wystawienia: "2025-02-01", 
        data_sprzedazy: "2025-02-02",
        
        miejsce: "Kraków",
        
        // Dane sprzedawcy (dostawcy) - prawa kolumna formularza
        sprzedawca: {
            nazwa: "Hurtownia Materiałów Biurowych S.A.",
            nip: "1234567819", 
            ulica: "ul. Magazynowa 7",
            kod: "30-001",
            miejscowosc: "Kraków",
            konto: "99 1020 5558 1111 2222 3333 4444"
        },
        
        pozycje: [
            { nazwa: "Papier ksero A4", ilosc: 10, jm: "szt.", cena_netto: 15, vat: "23" },
            { nazwa: "Tusz do drukarki", ilosc: 2, jm: "szt.", cena_netto: 120, vat: "23" },
            { nazwa: "Serwis ekspresu do kawy", ilosc: 1, jm: "szt.", cena_netto: 350, vat: "23" }
        ],
        
        termin_platnosci_dni: "14"
    };

    // === FUNKCJE POMOCNICZE ===
    const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

    const setVal = (selector, value) => {
        const $el = $(selector);
        if ($el.length) {
            $el.val(value);
            // Triggerujemy zdarzenia, aby data picker i przeliczniki załapały zmianę
            $el.trigger('change').trigger('input').trigger('blur').trigger('keyup');
            // Dla datepickera bootstrapowego czasem trzeba wywołać update
            if($el.parent().hasClass('date')) {
                $el.parent().datepicker('update', value);
            }
        } else {
            console.warn(`Nie znaleziono pola: ${selector}`);
        }
    };

    console.log("🚀 Rozpoczynam wypełnianie faktury kosztowej...");

    // 1. DANE NAGŁÓWKOWE (Daty)
    setVal('#numer_faktury', testData.numer);
    setVal('#data_wystawienia', testData.data_wystawienia);
    setVal('#miejsce', testData.miejsce);
    setVal('#data_sprzedazy', testData.data_sprzedazy);

    // 2. DANE SPRZEDAWCY (Prawa kolumna - ID z końcówką _n)
    if($('#nabywca_more').is(':visible') && !$('#nr_konta_bankowego_n').is(':visible')) {
        $('#nabywca_more').click();
        await sleep(200);
    }

    setVal('#nazwa_n', testData.sprzedawca.nazwa);
    setVal('#nip_n', testData.sprzedawca.nip);
    setVal('#ulica_i_numer_n', testData.sprzedawca.ulica);
    setVal('#kod_pocztowy_n', testData.sprzedawca.kod);
    setVal('#miejscowosc_n', testData.sprzedawca.miejscowosc);
    setVal('#nr_konta_bankowego_n', testData.sprzedawca.konto);

    // 3. POZYCJE NA FAKTURZE
    const addButton = $('#dodaj_pozycje_zamowienia_plus');

    for (let i = 0; i < testData.pozycje.length; i++) {
        const rowIndex = i + 1;
        const item = testData.pozycje[i];

        let rowExists = $(`#nazwa_${rowIndex}`).length > 0;

        if (!rowExists) {
            console.log(`➕ Dodaję pozycję nr ${rowIndex}`);
            addButton.click();
            await sleep(300);
        }

        setVal(`#nazwa_${rowIndex}`, item.nazwa);
        setVal(`#ilosc_${rowIndex}`, item.ilosc);
        
        const $jmSelect = $(`#jm_${rowIndex}`);
        if ($jmSelect.find(`option[value="${item.jm}"]`).length > 0) {
            setVal(`#jm_${rowIndex}`, item.jm);
        } else {
            setVal(`#jm_${rowIndex}`, 'inna');
        }

        setVal(`#vat_${rowIndex}`, item.vat);
        setVal(`#netto_${rowIndex}`, item.cena_netto);
    }

    // 4. TERMIN PŁATNOŚCI
    setVal('#termin_platnosci_dni', testData.termin_platnosci_dni);

    // Przeliczenie sum
    if (typeof oblicz_sumy === "function") {
        oblicz_sumy();
    }

    console.log("🏁 Gotowe! Daty ustawione na 1 i 2 lutego.");

})();