Impl # Fuentes: análisis y arquitectura de información

Análisis de las **53 fuentes** que hoy aparecen en `fuentes.html` (idénticas a `fuentes-tecnologias.md`), con dos propuestas para organizarlas y una recomendación basada en el propósito del sitio.

---

## 1. Qué hay en el corpus

| Dato | Valor |
|---|---|
| Fuentes totales | 53 |
| Orden actual | Alfabético por autor (APA 7) |
| Con autor personal | 34 |
| Con autor institucional (organización, empresa, medio o Wikipedia) | 19 |
| Publicadas en 2025–2026 | 42 (79 %) — 2026: 27 · 2025: 15 |
| Anteriores o sin fecha | 11 — 2021: 2 · 2023: 1 · 2024: 1 · s. f.: 7 |
| En español | 3 (Amnistía Internacional, *El Financiero*, *WIRED* en español) |
| En inglés | 50 |
| Secciones del sitio que respaldan | Sólo **Tecnologías**. **Casos no tiene bibliografía.** |

### Por tipo de fuente (quién habla)

| Tipo | Nº | Ejemplos |
|---|---|---|
| Periodismo | 27 | *404 Media*, *WIRED*, *The Guardian*, *The Washington Post*, *NPR*, *Forbes* |
| Sociedad civil, derechos humanos y digitales | 15 | EFF, ACLU, EPIC, Brennan Center, Amnistía, AFSC, BHRRC |
| Academia y análisis jurídico | 5 | Citizen Lab, *Big Data & Society*, *Berkeley Technology Law Journal* |
| Documentos primarios y voz corporativa | 3 | Solicitud FOIA de EPIC, catálogo de Cellebrite, sitio de Anduril |
| Referencia enciclopédica | 3 | Wikipedia (Clearview AI, Pen-Link, Zignal Labs) |

### Medios y autores recurrentes

- **Medios:** *404 Media* ×4 (+1 vía resumen de BHRRC), *WIRED* ×4, *The Guardian* ×3, Wikipedia ×3, y ×2 cada uno: EFF, ACLU, EPIC, Brennan Center, American Immigration Council, BHRRC, *Tech Policy Press*.
- **Autores:** Joseph Cox ×4, Sarah Mansoor ×2, Cooper Quintin ×2. El resto aparece una sola vez.

Lectura: **ningún autor concentra el corpus**, pero un puñado de medios especializados en tecnología y vigilancia, junto con organizaciones de derechos digitales, sostiene la mayor parte de las afirmaciones.

---

## 2. ¿Alfabético por autor, por medio o por fecha?

| Criterio | A favor | En contra (en este proyecto) |
|---|---|---|
| **Alfabético por autor** (actual) | Es la norma APA y sirve para encontrar una referencia que ya conoces. | El público no busca por "Cox, J." o "Needle, J. P.". 19 de 53 entradas tienen autor institucional, así que la lista mezcla personas, ONG, empresas y artículos de Wikipedia. Además dispersa un mismo tema: las 9 fuentes sobre Palantir quedan repartidas entre la A, la B, la C, la G, la H y la R. |
| **Alfabético por medio** | Muestra el peso de cada medio (*WIRED*, *404 Media*, *The Guardian*). | Sigue sin decir **de qué trata** cada fuente, y deja sin agrupar a las ONG y las empresas que publican en sus propios sitios. |
| **Cronológico** | Es útil porque los hechos cambian rápido. Por ejemplo, el contrato con Paragon se congeló en 2024, se reactivó en 2025 y el DHS lo negó en 2026. | Por sí solo no da ninguna estructura temática. |
| **Por tecnología o empresa** | Conecta cada afirmación del sitio con su respaldo. Es lo que necesita quien quiere **verificar o profundizar**. | Una fuente puede pertenecer a varios grupos, y mantenerlo requiere marcar las relaciones. |
| **Por tipo de fuente** | Hace visible la **pluralidad y la credibilidad** de la evidencia y separa la voz de las empresas de la de sus críticos. | No ayuda a navegar hacia una tecnología concreta. |

**Conclusión:** en un sitio de denuncia y memoria, lo relevante es la **trazabilidad**, es decir, poder responder "¿de dónde sale este dato?". El orden alfabético por autor sirve para citar, no para leer. Por eso conviene conservarlo como índice secundario y no como estructura principal.

---

## 3. Propuesta A: por tecnología o función de vigilancia

Agrupa las fuentes según **qué hace la tecnología**, siguiendo la misma lógica de la sección Tecnologías. Dentro de cada grupo, el orden es **del más reciente al más antiguo**. Cada fuente tiene un grupo principal, y las que tocan varios temas pueden enlazarse de forma cruzada.

| Grupo | Tecnologías del sitio | Nº | Fuentes (nº de la tabla del anexo) |
|---|---|---|---|
| **1. Palantir y su ecosistema** | Palantir, Gotham, Foundry, AIP, ImmigrationOS, ELITE, FALCON, ICM | 9 | 3, 4, 6, 7, 16, 20, 25, 28, 46 |
| **2. Biometría y reconocimiento facial** | NEC, Mobile Fortify, Clearview AI | 7 | 15, 18, 30, 33, 36, 42, 50 |
| **3. Forensia digital y *spyware*** | Cellebrite, Paragon Solutions, Finaldata | 6 | 13, 21, 29, 39, 40, 43 |
| **4. Redes sociales e inteligencia de fuentes abiertas** | ShadowDragon, SocialNet, Zignal Labs, Cobwebs (Tangles), Babel Street | 6 | 9, 10, 11, 22, 35, 53 |
| **5. Geolocalización y rastreo de dispositivos** | Webloc, Locate X, PenLink, L3Harris (*Stingrays*), Motorola Solutions (lectores de placas) | 10 | 1, 12, 14, 19, 23, 24, 41, 45, 48, 51 |
| **6. *Data brokers* y bases comerciales** | LexisNexis, Accurint, Thomson Reuters (CLEAR), ISO ClaimSearch | 4 | 17, 27, 38, 49 |
| **7. Frontera y defensa** | Anduril, L3Harris | 2 | 5, 34 |
| **8. Contexto: política, IA y sociedad** | Panorama general de ICE y el DHS, IA, género, universidades | 9 | 2, 8, 26, 31, 32, 37, 44, 47, 52 |

**Ventajas**
- Se puede enlazar en ambos sentidos: cada card de Tecnologías muestra sus fuentes, y cada fuente indica qué tecnología respalda.
- Deja ver los huecos de evidencia: el grupo 7 tiene 2 fuentes y el grupo 6 tiene 4.
- Sigue el modelo mental del lector, que llega por una tecnología, no por un autor.

**Costos**
- Hay que mantener la relación entre fuente y tecnología (sugerencia: un campo `tecnologias:` por fuente en el markdown).
- Algunas fuentes aparecen en varios grupos, como el *Washington Post* o el informe de Mijente reseñado por *The Guardian*.

### Ejemplo de cómo se vería

```
PALANTIR Y SU ECOSISTEMA                                    9 fuentes
─────────────────────────────────────────────────────────────────────
2026 · abr   Rumage, J. — Inside Palantir…              Built In · Periodismo
2026 · mar   Cox, J. — How Thomson Reuters powers ICE and Palantir
             404 Media · Periodismo · también en: Data brokers
2026 · ene   Haskins, C. y Kelly, M. — ICE is using Palantir's AI tools…
             WIRED · Periodismo
…
```

---

## 4. Propuesta B: por tipo de fuente

Agrupa las fuentes según **quién produce la información**. Dentro de cada grupo, el orden es **del más reciente al más antiguo**.

| Grupo | Nº | Qué aporta |
|---|---|---|
| **1. Periodismo de investigación y noticias** | 27 | Hechos, contratos, documentos filtrados y testimonios |
| **2. Sociedad civil y derechos humanos** | 15 | Análisis crítico, solicitudes de información pública (FOIA) y posicionamientos |
| **3. Academia y análisis jurídico** | 5 | Marco teórico y legal; la evidencia más sólida del corpus (Citizen Lab, revistas académicas) |
| **4. Documentos primarios y voz corporativa** | 3 | Lo que las empresas y los documentos oficiales dicen de sí mismos |
| **5. Referencias enciclopédicas** | 3 | Contexto general (Wikipedia) |

**Ventajas**
- Deja claro el **peso de la evidencia**: separa lo que dicen los críticos, los periodistas y las propias empresas.
- Muestra que el sitio no depende de una sola voz, lo que lo protege frente a la acusación de "propaganda".
- Es fácil de mantener: cada fuente pertenece a un solo grupo.

**Costos**
- No responde "¿qué fuentes hablan de Webloc?".
- El grupo 1 queda muy grande (27 fuentes) y vuelve a necesitar otro orden interno.

---

## 5. Recomendación

**Usar la Propuesta A como estructura principal y la B como etiqueta.** En concreto:

1. **Navegación por tecnología o función** (los 8 grupos de la Propuesta A), en el mismo orden visual que Tecnologías.
2. **Dentro de cada grupo, de lo más reciente a lo más antiguo.** El periodo del sitio (enero de 2025 a noviembre de 2026) y la velocidad con que cambian los contratos hacen que la fecha sea más relevante que el apellido.
3. **Una etiqueta de tipo** en cada fuente (Periodismo · Sociedad civil · Academia · Documento primario · Referencia), más una marca de idioma **[EN]**, porque el sitio está en español y 50 de las 53 fuentes están en inglés.
4. **Enlace en ambos sentidos con las cards de Tecnologías:** cada card termina con sus fuentes y cada fuente lleva a su tecnología.
5. **Conservar la lista APA alfabética completa** como "Índice completo / Cómo citar" al final de la página o detrás de un selector. Es la norma académica y no hay que perderla.

> **Estado (2026-12-01):** puntos 1, 2, 3 y 5 implementados en `fuentes.html`. Las fuentes que cubren varios temas aparecen en cada grupo relevante con la etiqueta "También en", por eso hay 60 entradas para 53 fuentes. Falta el punto 4 (enlazar las cards de Tecnologías con sus fuentes).

**Por qué:** el sitio se presenta como una herramienta para que el conocimiento sea "del conocimiento general" y para demostrar cómo opera ICE. Una demostración necesita que cada afirmación se pueda verificar en su propio contexto. El orden alfabético por autor no lo permite, y el orden por tecnología sí.

---

## 6. Huecos y problemas detectados

**Prioridad alta**
- **Los casos no tienen fuentes.** Los 56 casos de personas fallecidas no tienen bibliografía. En el texto sólo se nombran *Enlace Latino NC*, *WTVC*, *The Guardian* (×2) y *Miami New Times*, y ninguno aparece en la lista. Siendo una sección de memoria, cada caso debería citar al menos el comunicado de ICE sobre la muerte y una fuente periodística. Habría que crear un grupo **"Casos"**, o una fuente por card, siguiendo la misma lógica de la Propuesta A.
- **Fuentes citadas en el texto que no están en la lista:** *Star Tribune* y *The New York Times* (sección Thomson Reuters), Just Futures Law (FALCON), Mijente y Surveillance Resistance Lab (Anduril), y Surveillance Technology Oversight Project (Zignal Labs). Probablemente son citas de segunda mano. Hay que agregarlas o indicar "citado en…".

**Prioridad media**
- **Tecnologías sin fuente propia:** ShadowDragon y SocialNet no tienen ninguna fuente cuyo título las mencione. Finaldata depende sólo del *Washington Post*. Gotham, Foundry, AIP e ICM se apoyan en fuentes generales sobre Palantir.
- **Wikipedia respalda una cifra:** los "más de 70,000 millones" de imágenes de Clearview AI salen de Wikipedia. Conviene reemplazarla por la fuente original.
- **Fuentes que el texto no usa de forma visible:** *The Sacramento Bee* (Newsom), *The Cornell Daily Sun* (reclutamiento) y Stamboliev (IA y género). Encajan en el grupo "Contexto", pero vale la pena confirmar qué afirmación respaldan.

**Prioridad baja**
- La URL de Amnistía Internacional contiene restos de etiquetas (`strongestados-unidos…-strong`). Hay que comprobar que el enlace funcione.
- El resumen de BHRRC de 2025 enlaza a la versión `/es/` de una página cuyo título está en inglés.
- *El Financiero* y *NPR* aparecen a la vez como autor y como medio. APA 7 permite omitir el nombre del sitio cuando coincide con el autor.

---

## Anexo: clasificación de las 53 fuentes

Tipos: **P** periodismo · **S** sociedad civil · **A** academia o análisis jurídico · **D** documento primario o voz corporativa · **R** referencia. Los números de grupo corresponden a la Propuesta A.

| # | Fuente | Medio o editor | Año | Tipo | Grupo A | Tecnologías |
|---|---|---|---|---|---|---|
| 1 | American Friends Service Committee | AFSC Investigate | 2024 | S | 5 | L3Harris |
| 2 | American Immigration Council | AIC | 2025 | S | 8 | IA en ICE (general) |
| 3 | American Immigration Council | AIC | 2025 | S | 1 | ImmigrationOS, Palantir |
| 4 | Amnistía Internacional | Amnistía | 2025 | S | 1 | Palantir, Babel Street |
| 5 | Anduril | Sitio corporativo | s. f. | D | 7 | Anduril |
| 6 | Bennett, N. | *The Conversation* | 2025 | A | 1 | Palantir |
| 7 | Bhuiyan, J. | *The Guardian* | 2025 | P | 1 | Palantir, FALCON, ICM |
| 8 | Boycott Citizens | Boycott Citizens | s. f. | S | 8 | Empresas contratistas de ICE |
| 9 | Brennan Center for Justice | Brennan Center | 2023 | S | 4 | Monitoreo de redes sociales (DHS) |
| 10 | Brewster, T. | *Forbes* | 2025 | P | 4 | Cobwebs (Tangles) |
| 11 | Business & Human Rights Resource Centre | BHRRC (vía *The Tech Buzz*) | 2025 | S | 4 | Zignal Labs |
| 12 | Business & Human Rights Resource Centre | BHRRC (vía *404 Media*, *Le Point*) | 2026 | S | 5 | PenLink |
| 13 | Cellebrite | Catálogo corporativo | 2021 | D | 3 | Cellebrite |
| 14 | Christl, W., et al. | The Citizen Lab | 2026 | A | 5 | Webloc, PenLink |
| 15 | Clearview AI | Wikipedia | s. f. | R | 2 | Clearview AI |
| 16 | Community Justice Exchange | abolishdatacrim.org | s. f. | S | 1 | FALCON |
| 17 | Cox, J. | *404 Media* | 2025 | P | 6 | ISO ClaimSearch |
| 18 | Cox, J. | *404 Media* | 2025 | P | 2 | Clearview AI |
| 19 | Cox, J. | *404 Media* | 2026 | P | 5 | Webloc, Tangles (PenLink) |
| 20 | Cox, J. | *404 Media* | 2026 | P | 1 | Thomson Reuters (CLEAR), Palantir, ELITE |
| 21 | Dou, E., Galocha, A., y Schaul, K. | *The Washington Post* | 2026 | P | 3 | Cellebrite, Paragon, Finaldata |
| 22 | Electronic Privacy Information Center | EPIC (solicitud FOIA) | 2021 | D | 4 | Babel Street |
| 23 | Electronic Privacy Information Center | EPIC | s. f. | S | 5 | Locate X (datos de telemetría comercial) |
| 24 | El Financiero | *El Financiero* | 2026 | P | 5 | Webloc |
| 25 | González, F. | *WIRED* en español | 2025 | P | 1 | Palantir |
| 26 | Graham, A., y Russell, L. | *The Sacramento Bee* | 2026 | P | 8 | Contexto político |
| 27 | Guerrero, M. | *In These Times* | 2025 | P | 6 | Thomson Reuters (CLEAR), *data brokers* |
| 28 | Haskins, C., y Kelly, M. | *WIRED* | 2026 | P | 1 | Palantir (IA) |
| 29 | Heilweil, R. | *FedScoop* | 2025 | P | 3 | Cellebrite |
| 30 | Kimery, A. | *Biometric Update* | 2026 | P | 2 | NEC, Mobile Fortify |
| 31 | Landrum, I. | *Tech Policy Press* | 2026 | P | 8 | IA en ICE (general) |
| 32 | Levinson-Waldman, R., y Ruppert, M. | Brennan Center | 2026 | S | 8 | Herramientas del DHS (general) |
| 33 | Mansoor, S. | *The Guardian* | 2026 | P | 2 | Mobile Fortify |
| 34 | Mansoor, S. | *The Guardian* | 2026 | P | 7 | Anduril (informe de Mijente y otros) |
| 35 | Martucci, B. | *Minnesota Reformer* | 2026 | P | 4 | Zignal Labs |
| 36 | Mehrotra, D. | *WIRED* | 2026 | P | 2 | Clearview AI |
| 37 | Moini, N., y Finn, E. | *MPR News* (pódcast) | 2026 | P | 8 | Datos de teléfono e internet (general) |
| 38 | Needle, J. P., y Rubel, A. | *Big Data & Society* | 2025 | A | 6 | LexisNexis, Accurint |
| 39 | NPR | *NPR* | 2026 | P | 3 | Paragon Solutions |
| 40 | OACRA | *OACRA News & Policy Review* | 2026 | P | 3 | Cellebrite |
| 41 | Pen-Link | Wikipedia | s. f. | R | 5 | PenLink |
| 42 | Piepgrass, S. C., et al. | *Privacy + Cyber + AI* (Troutman) | 2025 | A | 2 | Clearview AI |
| 43 | Quintin, C. | EFF | 2025 | S | 3 | Paragon Solutions |
| 44 | Quintin, C. | EFF | 2026 | S | 8 | Compras de vigilancia de ICE (general), Motorola |
| 45 | Rahman, B. | *Newsweek* | 2026 | P | 5 | Datos de ubicación |
| 46 | Rumage, J. | *Built In* | 2026 | P | 1 | Palantir |
| 47 | Stamboliev, E. | *Tech Policy Press* | 2026 | P | 8 | IA y género |
| 48 | Stanley, J. | ACLU | 2026 | S | 5 | Motorola Solutions (lectores de placas) |
| 49 | Thakker, K. | *Berkeley Technology Law Journal* | 2026 | A | 6 | LexisNexis, Thomson Reuters |
| 50 | Varner, M., y Cameron, D. | *WIRED* | 2026 | P | 2 | NEC, Mobile Fortify |
| 51 | Venkatesh, A., y Yu, L. | ACLU | 2026 | S | 5 | Compra de datos sin orden judicial (PenLink) |
| 52 | Vink, A. | *The Cornell Daily Sun* | 2026 | P | 8 | Reclutamiento universitario |
| 53 | Zignal Labs | Wikipedia | s. f. | R | 4 | Zignal Labs |

> El grupo y las tecnologías se asignaron a partir del título, la URL y el uso de cada fuente en `tecnologias.md`. Conviene revisar contra el contenido completo las fuentes 26, 34, 37, 44 y 45, que cubren varios temas.
