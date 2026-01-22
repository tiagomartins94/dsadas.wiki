<div class="card-body d-flex flex-column justify-content-start align-items-center gap-3">

    <div id="dropZone" class="w-100 p-3 text-center border rounded">
        <strong>Arraste e solte um arquivo CSV aqui</strong><br/>
        <small>(ou clique aqui para selecionar)</small>
    </div>

    <form method="post" id="uploadForm" enctype="multipart/form-data">
        <input type="file" name="file" id="csvDropInput" accept=".csv" hidden />
    </form>

    <!-- Container que será resetado -->
    {% if final_filename %}
    <div id="resultContainer">
        <p id="fileNameText">Arquivo gerado: {{ final_filename }}</p>
        <a id="downloadBtn" class="btn btn-success"
           href="{{ url_for('download_file', filename=final_filename) }}">
            Baixar arquivo
        </a>
    </div>
    {% endif %}
</div>
