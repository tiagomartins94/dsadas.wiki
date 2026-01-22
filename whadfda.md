document.addEventListener("DOMContentLoaded", () => {
    const dropZone = document.getElementById("dropZone");
    const fileInput = document.getElementById("csvDropInput");
    const form = document.getElementById("uploadForm");
    const resetBtn = document.getElementById("resetBtn");

    // Clique abre file picker
    dropZone.addEventListener("click", () => {
        fileInput.click();
    });

    // Drag visual feedback
    dropZone.addEventListener("dragover", (e) => {
        e.preventDefault();
        dropZone.classList.add("bg-light");
    });

    dropZone.addEventListener("dragleave", () => {
        dropZone.classList.remove("bg-light");
    });

    // Drop → submit automático
    dropZone.addEventListener("drop", (e) => {
        e.preventDefault();
        dropZone.classList.remove("bg-light");

        const files = e.dataTransfer.files;
        if (!files || files.length === 0) return;

        fileInput.files = files;
        form.submit(); // 🔥 submit automático
    });

    // Caso selecione pelo file picker
    fileInput.addEventListener("change", () => {
        if (fileInput.files.length > 0) {
            form.submit();
        }
    });

    // Resetar para enviar outro arquivo
    if (resetBtn) {
        resetBtn.addEventListener("click", () => {
            fileInput.value = "";
            location.reload(); // ou esconder botão + limpar input
        });
    }
});
