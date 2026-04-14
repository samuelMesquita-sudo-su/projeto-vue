<script setup lang="ts">
import { ref } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import type Funcionario from './models/Funcionario';

const ordenacao = ref('');

const isModalOpen = ref(false);

const erros = ref<string[]>([]);

const funcionarios = ref([] as Funcionario[]);

const funcionario = ref({
  nome: '',
  email: '',
  cargo: '',
  salario: 0
} as Funcionario);

 funcionarios.value = [
  {
    id: 1,
    nome: 'Mark',
    cargo: 'Diretor',
    email: 'mark@example.com',
    salario: 5000.00
  },
  {
    id: 2,
    nome: 'Jacob',
    cargo: 'Gerente',
    email: 'jacob@example.com',
    salario: 4000.00
  }
]

function adicionarFuncionario() {
  erros.value = [];
  const isEmail = /^.+@.+\..+$/;

  funcionario.value.nome = funcionario.value.nome.trim();
  funcionario.value.email = funcionario.value.email.trim();
  funcionario.value.cargo = funcionario.value.cargo.trim();
  funcionario.value.salario = parseFloat(funcionario.value.salario.toString());


  if (funcionario.value.nome === '') {
    erros.value.push('O nome é obrigatório.');
  }

  if (isEmail.test(funcionario.value.email) === false || funcionarios.value.some(f => f.email === funcionario.value.email) ) {
    erros.value.push('O email é inválido ou já existe.');
  }

  if (funcionario.value.cargo.length === 0) {
    erros.value.push('O cargo é obrigatório.');
  }

  if (funcionario.value.salario <= 1) {
    erros.value.push('O salário não pode ser negativo ou zero.');
  } 

  if (erros.value.length > 0) {
    alert('Erros encontrados:\n' + erros.value.join('\n'));
    return;
  }
  
  funcionario.value.salario = parseFloat(funcionario.value.salario.toFixed(2));

  if (funcionario.value.cargo === '1') {
    funcionario.value.cargo = 'Diretor';
  } else if (funcionario.value.cargo === '2') {
    funcionario.value.cargo = 'Gerente';
  } else if (funcionario.value.cargo === '3') {
    funcionario.value.cargo = 'Dev Junior';
  } else if (funcionario.value.cargo === '4') {
    funcionario.value.cargo = 'Estagiário';
  } else if (funcionario.value.cargo === '5') {
    funcionario.value.cargo = 'Jovem aprendiz';
  } else if (funcionario.value.cargo === '6') {
    funcionario.value.cargo = 'Dev Senior';
  } else if (funcionario.value.cargo === '7') {
    funcionario.value.cargo = 'Dev Pleno';
  }

  if(erros.value.length === 0){
      alert('Dados salvos com sucesso!');
      funcionarios.value.push({...funcionario.value});
      
      funcionario.value = {
        id : funcionarios.value.length + 1,
        nome: '',
        email: '',
        cargo: '',
        salario: 0
      } as Funcionario;
    }
}




function editar(funcionarioId : number) {
  isModalOpen.value = true;
  const funcionarioParaEditar = funcionarios.value.find(f => f.id === funcionarioId);
  if (funcionarioParaEditar) {
    funcionario.value = { ...funcionarioParaEditar };
  }
}

function salvarAlteracoes() {
  const index = funcionarios.value.findIndex(f => f.id === funcionario.value.id);
  if (index !== -1) {
    funcionarios.value[index] = { ...funcionario.value };
    isModalOpen.value = false;
  }
}

function excluir(funcionarioId : number) {
  const index = funcionarios.value.findIndex(f => f.id === funcionarioId);
  if (index !== -1) {
    funcionarios.value.splice(index, 1);
  }
}



function ordenarFuncionarios() {
  if (ordenacao.value === '1') {
    funcionarios.value.sort((a, b) => a.nome.localeCompare(b.nome));
  } else if (ordenacao.value === '2') {
    funcionarios.value.sort((a, b) => a.cargo.localeCompare(b.cargo));
  } else if (ordenacao.value === '3') {
    funcionarios.value.sort((a, b) => Number(b.salario - a.salario));
  }
}

</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <header>
          <nav class="navbar navbar-expand-lg navbar-light bg-light">
          <a class="navbar-brand" href="#">SENAI</a>
          <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
          </button>
          <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
              <li class="nav-item active">
                <a class="nav-link" href="#">Home</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="#">Sobre</a>
              </li>
            </ul>
          </div>
        </nav>
        </header>

        <main class="col">
          <form action="">
            <div class="mb-3">
              <label class="form-label">Nome</label>
              <input v-model="funcionario.nome" type="text" class="form-control" >
            </div>
            <div class="mb-3">
              <label class="form-label">Email</label>
              <input v-model="funcionario.email" type="email" class="form-control" aria-describedby="emailHelp">
            </div>
            <div class="mb-3">
              <label class="form-label">Cargo</label>
              <select v-model="funcionario.cargo" class="form-select" >
                <option selected>Adicione um Cargo...</option>
                <option value="1">Diretor</option>
                <option value="2">Gerente</option>
                <option value="3">Dev Junior</option>
                <option value="4">Estagiário</option>
                <option value="5">Jovem aprendiz</option>
                <option value="6">Dev Senior</option>
                <option value="7">Dev Pleno</option>
              </select>
            </div>
            <div class="mb-3">
              <label class="form-label">Salário</label>
              <input v-model="funcionario.salario" type="number" class="form-control" step="0.01" min="0">
            </div>
            <button type="button" class="btn btn-primary" @click="adicionarFuncionario">
              salvar
            </button>
          </form>
          <br>

          <div class="mb-3">
             <label class="form-label">Ordenação</label>
              <select v-model="ordenacao"  class="form-select" @change="ordenarFuncionarios">
                <option selected>Adicione um Cargo...</option>
                <option value="1" >Nome</option>
                <option value="2" >Cargo</option>
                <option value="3" >Salario</option>
              </select>
          </div>



          <!-- Modal -->
          <div v-if="isModalOpen" class="modal fade" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog">
              <div class="modal-content">
                <div class="modal-header">
                  <h1 class="modal-title fs-5">Editar Funcionário</h1>
                  <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                  <div class="mb-3">
                    <label class="form-label">Nome</label>
                    <input v-model="funcionario.nome" type="text" class="form-control" >
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Email</label>
                    <input v-model="funcionario.email" type="email" class="form-control" aria-describedby="emailHelp">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Cargo</label>
                    <select v-model="funcionario.cargo" class="form-select" >
                      <option selected>Adicione um Cargo...</option>
                      <option value="1">Diretor</option>
                      <option value="2">Gerente</option>
                      <option value="3">Dev Junior</option>
                      <option value="4">Estagiário</option>
                      <option value="5">Jovem aprendiz</option>
                      <option value="6">Dev Senior</option>
                      <option value="7">Dev Pleno</option>
                    </select>
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Salário</label>
                    <input v-model="funcionario.salario" type="number" class="form-control" step="0.01" min="0">
                  </div>
                    <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                    <button type="button" class="btn btn-primary" @click="salvarAlteracoes">Save changes</button>
                  </div>
                  <div v-if="erros.length" class="alert alert-danger">
                    <ul>
                      <li v-for="erro in erros" :key="erro">{{ erro }}</li>
                    </ul>
                  </div>

                  <div v-else class="alert alert-success">
                    Dados salvos com sucesso!
                  </div>
                </div>
                
              </div>
            </div>
          </div>


        </main>

        <footer>
          <table class="table">
            <thead>
              <tr>
                <th scope="col">#</th>
                <th scope="col">Nome</th>
                <th scope="col">Email</th>
                <th scope="col">Cargo</th>
                <th scope="col">Salário</th>
                <th scope="col">Ações</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="funcionario in funcionarios" :key="funcionario.id">
                <th scope="row"></th>
                <td>{{ funcionario.nome }}</td>
                <td>{{ funcionario.email }}</td>
                <td>{{ funcionario.cargo }}</td>
                <td>R$ {{ funcionario.salario.toFixed(2) }}</td>
                <td>
                  <button class="btn btn-sm btn-outline-primary" @click="editar(funcionario.id)" >Editar</button>
                  <button class="btn btn-sm btn-outline-danger" @click="excluir(funcionario.id)">Excluir</button>
                </td>
              </tr>
            </tbody>
          </table>
        </footer>
      </div>
    </div>
  </div> 
</template>


<!--data-bs-toggle="modal" data-bs-target="#exampleModal"-->