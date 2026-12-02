const alunos = [];

function cadastrarAluno() {
    const nome = document.getElementById("nome").value;
    const lista = document.getElementById("lista-alunos");

    if (nome.trim() === "") {
        alert("Digite o nome do aluno.");
        return;
    }

    alunos.push(nome);

    const item = document.createElement("li");
    item.textContent = nome;
    lista.appendChild(item);

    document.getElementById("nome").value = "";
}
