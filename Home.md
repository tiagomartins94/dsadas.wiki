<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Importar CSV</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
<style>
#dropZone {
  border: 2px dashed #6c757d;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}
#dropZone.dragover {
  background-color: #f1f5ff;
  border-color: #0d6efd;
}
</style>
</head>
<body>

<div class="container-fluid py-3" style="margin-top:100px;">
  <div class="row">
    <div class="col-md-4 col-lg-3">
      <div class="card h-100">
        <div class="card-header d-flex justify-content-between align-items-center">
          <p class="text-primary fw-bold m-0">Importar CSV</p>
          <span class="badge bg-primary">Validação</span>
        </div>

        <div class="card-body d-flex flex-column gap-3 align-items-center">
          <div id="dropZone" class="w-100 p-4 text-center">
            <strong>Arraste e solte um arquivo CSV aqui</strong><br>
            <small>(ou clique para selecionar)</small>
          </div>

          <input type="file" id="csvDropInput" accept=".csv" hidden>

          <button id="confirmSendBtn" class="btn btn-primary w-100 d-none">
            Confirmar e Enviar
          </button>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
const dropZone = document.getElementById('dropZone');
const fileInput = document.getElementById('csvDropInput');
const confirmBtn = document.getElementById('confirmSendBtn');

dropZone.addEventListener('click', () => fileInput.click());

dropZone.addEventListener('dragover', (e) => {
  e.preventDefault();
  dropZone.classList.add('dragover');
});

dropZone.addEventListener('dragleave', () => {
  dropZone.classList.remove('dragover');
});

dropZone.addEventListener('drop', (e) => {
  e.preventDefault();
  dropZone.classList.remove('dragover');

  const file = e.dataTransfer.files[0];
  validateFile(file);
});

fileInput.addEventListener('change', () => {
  const file = fileInput.files[0];
  validateFile(file);
});

function validateFile(file) {
  if (!file) return;

  if (file.type !== 'text/csv' && !file.name.endsWith('.csv')) {
    alert('Arquivo inválido. Apenas CSV.');
    reset();
    return;
  }

  dropZone.innerHTML = `<strong>${file.name}</strong>`;
  confirmBtn.classList.remove('d-none');
}

function reset() {
  fileInput.value = '';
  confirmBtn.classList.add('d-none');
  dropZone.innerHTML = `
    <strong>Arraste e solte um arquivo CSV aqui</strong><br>
    <small>(ou clique para selecionar)</small>
  `;
}

confirmBtn.addEventListener('click', () => {
  const file = fileInput.files[0];
  if (!file) return;
  console.log('Arquivo pronto para envio:', file);
});
</script>

</body>
</html>
