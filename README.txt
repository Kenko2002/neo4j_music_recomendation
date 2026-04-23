PASSO 1: Configuração
Precisamos criar algumas constraints!

CREATE CONSTRAINT IF NOT EXISTS FOR (u:Usuario) REQUIRE u.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (m:Musica) REQUIRE m.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (a:Artista) REQUIRE a.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (g:Genero) REQUIRE g.id IS UNIQUE;
CREATE INDEX IF NOT EXISTS FOR (m:Musica) ON (m.titulo);
CREATE INDEX IF NOT EXISTS FOR (a:Artista) ON (a.nome);

Passo 2: Carga de Dados

CREATE (g1:Genero {id: 1, nome: 'Rock'})
CREATE (g2:Genero {id: 2, nome: 'Pop'})
CREATE (g3:Genero {id: 3, nome: 'Heavy Metal'})

CREATE (a1:Artista {id: 10, nome: 'Queen'})
CREATE (a2:Artista {id: 11, nome: 'Dua Lipa'})
CREATE (a3:Artista {id: 12, nome: 'Metallica'})

CREATE (m1:Musica {id: 100, titulo: 'Bohemian Rhapsody'})
CREATE (m2:Musica {id: 101, titulo: 'Don’t Stop Me Now'})
CREATE (m3:Musica {id: 102, titulo: 'Levitating'})
CREATE (m4:Musica {id: 103, titulo: 'Enter Sandman'})

CREATE (m1)-[:DE_AUTORIA_DE]->(a1), (m1)-[:DO_GENERO]->(g1)
CREATE (m2)-[:DE_AUTORIA_DE]->(a1), (m2)-[:DO_GENERO]->(g1)
CREATE (m3)-[:DE_AUTORIA_DE]->(a2), (m3)-[:DO_GENERO]->(g2)
CREATE (m4)-[:DE_AUTORIA_DE]->(a3), (m4)-[:DO_GENERO]->(g3)

CREATE (u1:Usuario {id: 50, nome: 'Alice'})
CREATE (u2:Usuario {id: 51, nome: 'Bob'})
CREATE (u3:Usuario {id: 52, nome: 'Charlie'})

CREATE (u1)-[:CURTIU]->(m1)
CREATE (u1)-[:SEGUIU]->(a1)

CREATE (u2)-[:CURTIU]->(m1)
CREATE (u2)-[:CURTIU]->(m4)

CREATE (u3)-[:CURTIU]->(m3)
CREATE (u3)-[:SEGUIU]->(a2)


Passo 3: Algoritmos de Recomendação (Cypher)

// Recomendar músicas do mesmo gênero que Alice curtiu, mas que ela ainda não ouviu
MATCH (u:Usuario {nome: 'Alice'})-[:CURTIU]->(m:Musica)-[:DO_GENERO]->(g:Genero)
MATCH (recomendacao:Musica)-[:DO_GENERO]->(g)
WHERE NOT (u)-[:CURTIU]->(recomendacao)
RETURN DISTINCT recomendacao.titulo AS Sugestao, g.nome AS Genero

// Recomendação baseada em usuários com gostos similares (Bob e Alice gostam de Queen)
MATCH (u:Usuario {nome: 'Alice'})-[:CURTIU]->(:Musica)<-[:CURTIU]-(outro:Usuario)
MATCH (outro)-[:CURTIU]->(musicaSugerida:Musica)
WHERE u <> outro 
  AND NOT (u)-[:CURTIU]->(musicaSugerida)
RETURN musicaSugerida.titulo, count(*) AS ForcaDaRecomendacao
ORDER BY ForcaDaRecomendacao DESC

// Recomendação Híbrida com Ranking (Sugira artistas baseados no gênero que você mais ouve e nos artistas que seus 'vizinhos' de gosto seguem)
MATCH (u:Usuario {nome: 'Alice'})-[:CURTIU]->(m:Musica)-[:DO_GENERO]->(g:Genero)
WITH u, g, count(m) AS afinidade_genero
MATCH (artistaSugerido:Artista)-[:DE_AUTORIA_DE]-(musica:Musica)-[:DO_GENERO]->(g)
WHERE NOT (u)-[:SEGUIU]->(artistaSugerido)
RETURN artistaSugerido.nome, afinidade_genero
ORDER BY afinidade_genero DESC
LIMIT 5

Etapa 4:Consultas de Análise e Métricas

// query para ver qual é o genero mais popular do banco
MATCH (m:Musica)-[:DO_GENERO]->(g:Genero)
RETURN g.nome, count(m) AS qtd_musicas
ORDER BY qtd_musicas DESC

// Ranking de artistas mais seguidos
MATCH (u:Usuario)-[:SEGUIU]->(a:Artista)
RETURN a.nome, count(u) AS seguidores
ORDER BY seguidores DESC

// Descobrir "bolhas" (Usuários que só ouvem um gênero específico)
MATCH (u:Usuario)-[:CURTIU]->(m:Musica)-[:DO_GENERO]->(g:Genero)
WITH u, count(DISTINCT g) AS qtd_generos
WHERE qtd_generos = 1
RETURN u.nome, qtd_generos