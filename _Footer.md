document.addEventListener("DOMContentLoaded", () => {
    const dropZone = document.getElementById("dropZone");
    const fileInput = document.getElementById("csvDropInput");
    const form = document.getElementById("uploadForm");
    const downloadBtn = document.getElementById("downloadBtn");
    const resultContainer = document.getElementById("resultContainer");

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
        form.submit();
    });

    // Caso selecione pelo file picker
    fileInput.addEventListener("change", () => {
        if (fileInput.files.length > 0) {
            form.submit();
        }
    });

    // Resetar interface após clicar no botão de download
    if (downloadBtn) {
        downloadBtn.addEventListener("click", () => {
            // Esconde o container de resultado
            if (resultContainer) resultContainer.style.display = "none";

            // Limpa o input de arquivo
            fileInput.value = "";

            // Opcional: animação ou feedback visual
            dropZone.classList.remove("bg-light");
        });
    }
});
