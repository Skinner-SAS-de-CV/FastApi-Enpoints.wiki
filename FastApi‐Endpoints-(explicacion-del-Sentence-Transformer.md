Welcome to the FastApi-Enpoints wiki!
Ok lo hare resumidamente para que usamos Sentense Transformer y la API de OpenAI.

¿Qué rol cumple SentenceTransformer?

`model = SentenceTransformer("all-MiniLM-L6-v2") `
Este modelo es un modelo de similitud semántica, que lo usamos acá:

`def match_resume_to_job(resume_text: str, funciones_del_trabajo: str) -> float: embeddings = model.encode([resume_text, funciones_del_trabajo], convert_to_tensor=True) score = util.pytorch_cos_sim(embeddings[0], embeddings[1]).item() return round(score, 2)` 
¿Qué hace?

Calcula qué tan similar es el contenido del CV con la descripción del trabajo (funciones).

Esto NO genera texto, ni interpreta como el GPT-4o-mini.

Devuelve un número entre -1 y 1 que indica la similitud semántica (match score) y es el puntaje que vez cuando da el Feedback.

Usos ideales:

Ranking de candidatos.

Filtros automáticos.

Matching en tiempo real.

Podes encontrar mas informacion en la Documentacion.
[[Sentence Transformer](https://sbert.net/docs/sentence_transformer/usage/semantic_textual_similarity.html)](https://github.com/Skinner-SAS-de-CV/FastApi-Enpoints/issues/url)

¿Qué rol cumple gpt-4o-mini de OpenAI?

Genera texto natural (feedback).

Resume fortalezas y debilidades.

Explica el razonamiento del análisis.

Usa comprensión contextual avanzada (como un evaluador humano).

Usos ideales:

Crear explicaciones personalizadas.

Generar feedback profesional(según el promt que le hemos ordenado que haga).

¿Necesitas ambos? ¿O uno solo?
Lo ideal es usar ambos.

SentenceTransformer es como un motor de búsqueda rápido de similitud.
la API es como un asesor humano que analiza, argumenta y redacta conclusiones.