from flask import Flask, request, render_template
import pandas as pd

app = Flask(__name__)

# Serve a página HTML
@app.route("/tribeit", methods=["GET"])
def tribeit():
    return render_template("tribeit.html")

# Endpoint de upload
@app.route("/upload", methods=["POST"])
def upload():
    file = request.files.get("file")
    if not file or file.filename == "":
        return "Nenhum arquivo enviado", 400
    try:
        df = pd.read_csv(file, encoding="utf-8", sep=",")
        # Retorna HTML da tabela
        return df.head(5).to_html(
            index=False,
            classes="table table-striped table-bordered",
            border=0,
            table_id="employeeTable"
        )
    except Exception as e:
        return str(e), 500



<form method="post" id="uploadForm" enctype="multipart/form-data">
  <input type="file" name="file" id="csvDropInput" accept=".csv" hidden />
  <button type="submit" id="confirmSendBtn" class="btn w-100">
    <i class="fa-solid fa-paper-plane"></i> Confirmar e Enviar
  </button>
</form>

<div class="col-md-8 col-lg-9 col-xl-8" id="tabelaContainer">
  <div class="card h-100">
    <div class="card-header py-3 d-flex align-items-center justify-content-between">
      <p class="text-primary m-0 fw-bold">Diretório</p>
      <small class="text-muted" id="csvMeta"></small>
    </div>
    <div class="card-body table-container">
      <table id="employeeTable" class="table table-striped table-bordered display nowrap">
        <!-- O conteúdo será injetado via JS -->
      </table>
    </div>
  </div>
</div>


<script>
const uploadForm = document.getElementById("uploadForm");
const fileInput = document.getElementById("csvDropInput");
const tableContainer = document.getElementById("tabelaContainer");

// Mostrar botão quando selecionar arquivo (opcional)
fileInput.addEventListener("change", () => {
  document.getElementById("confirmSendBtn").classList.remove("d-none");
});

uploadForm.addEventListener("submit", function(e) {
  e.preventDefault(); // Evita reload da página

  const formData = new FormData(this);

  fetch("/upload", {
    method: "POST",
    body: formData
  })
  .then(response => response.text())
  .then(html => {
    // Substitui o conteúdo da tabela
    document.getElementById("employeeTable").outerHTML = html;
  })
  .catch(err => console.error("Erro no upload:", err));
});
</script>
