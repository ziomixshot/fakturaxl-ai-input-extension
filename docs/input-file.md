(function uploadVirtualFile() {
    // === KONFIGURACJA ===
    const fileName = "5459051841.pdf"; // Nazwa pliku, o którą prosiłeś
    const fileContent = "To jest testowa tresc pliku PDF generowana przez skrypt."; // Treść pliku (dla PDF to nie będzie poprawny format, ale plik się prześle)
    
    // Tworzenie wirtualnego pliku w pamięci
    const blob = new Blob([fileContent], { type: "application/pdf" });
    const file = new File([blob], fileName, { type: "application/pdf" });

    // === WYSYŁANIE DO DROPZONE ===
    
    // Sprawdzamy, czy biblioteka Dropzone jest załadowana i czy istnieje instancja
    if (typeof Dropzone !== 'undefined' && Dropzone.instances.length > 0) {
        
        // Bierzemy pierwszą instancję Dropzone na stronie (zazwyczaj jest tylko jedna do załączników)
        const myDropzone = Dropzone.instances[0];
        
        console.log(`📂 Dodaję plik: ${fileName} do strefy zrzutu...`);
        
        // Funkcja addFile automatycznie dodaje plik do kolejki, pokazuje miniaturkę i (zazwyczaj) zaczyna wysyłanie
        myDropzone.addFile(file);
        
        console.log("✅ Plik dodany do kolejki wysyłania.");
        
    } else {
        // Metoda zapasowa - próba symulacji inputa, jeśli Dropzone nie jest dostępny globalnie
        console.warn("⚠️ Nie znaleziono instancji Dropzone. Próbuję metody alternatywnej przez ukryty input...");
        
        const hiddenInput = document.querySelector('input.dz-hidden-input');
        if (hiddenInput) {
            const dataTransfer = new DataTransfer();
            dataTransfer.items.add(file);
            hiddenInput.files = dataTransfer.files;
            
            // Wywołujemy zmianę, żeby Dropzone to wykrył
            hiddenInput.dispatchEvent(new Event('change', { bubbles: true }));
            console.log("✅ Wymuszono zmianę na ukrytym polu input.");
        } else {
            console.error("❌ Nie udało się znaleźć mechanizmu uploadu (ani Dropzone, ani input).");
        }
    }
})();