document.addEventListener("DOMContentLoaded", () => {
    const dropZone = document.getElementById("dropZone");
    const fileInput = document.getElementById("csvDropInput");
    const form = document.getElementById("uploadForm");
    const downloadBtn = document.getElementById("downloadBtn");
    const resultContainer = document.getElementById("resultContainer");

    dropZone.addEventListener("click", () => fileInput.click());
    dropZone.addEventListener("dragover", (e) => { e.preventDefault(); dropZone.classList.add("bg-light"); });
    dropZone.addEventListener("dragleave", () => dropZone.classList.remove("bg-light"));

    dropZone.addEventListener("drop", (e) => {
        e.preventDefault();
        dropZone.classList.remove("bg-light");
        const files = e.dataTransfer.files;
        if (!files || files.length === 0) return;
        fileInput.files = files;
        form.submit();
    });

    fileInput.addEventListener("change", () => {
        if (fileInput.files.length > 0) form.submit();
    });

    if (downloadBtn) {
        downloadBtn.addEventListener("click", () => {
            if (resultContainer) resultContainer.style.display = "none";
            fileInput.value = "";
            dropZone.classList.remove("bg-light");
        });
    }
});
