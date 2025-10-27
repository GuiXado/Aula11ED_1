# Aula11ED_1
## Atividade 1

1. No Java, existe uma coleção chamada ArrayList que unindo elementos estáticos e dinâmicos, se comporta como uma Lista Encadeada. Essa coleção, além das operações previstas para listas, tem a operação clean, que nada mais é do que fazer com que a lista fique sem elementos. Atualizar o código que gerou a biblioteca da Lista Encadeada para incluir a operação clean e gerar novamente a biblioteca.

Código adicionado:

public void clean() throws Exception {

		if (isEmpty()) throw new Exception("Lista Vazia");
		
		primeiro = null;
		
	}
