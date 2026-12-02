# TAREA 03: ANÁLISIS DE LENGUAJE DE SCRIPT DE LADO CLIENTE

**Asignatura:** Lenguaje de Marcas  
**Autor:** Iván Villarrubia Moreno

## Índice

- [Enunciado](#enunciado)
- [Introducción](#introducción)
- [1. Identificación de etiquetas, elementos y atributos](#1-identificación-de-etiquetas-elementos-y-atributos)
- [2. Jerarquía del documento XML](#2-jerarquía-del-documento-xml)
- [3. Código XML y DTD interna](#3-código-xml-y-dtd-interna)
- [Conclusión](#conclusión)
- [Bibliografía](#bibliografía)

## Enunciado

Como profesional con experiencia en el desarrollo de aplicaciones informáticas, sabés trabajar con diferentes lenguajes, pero, para actualizarte y no olvidar conceptos, sueles investigar y refrescar información cada cierto tiempo. Ahora mismo estás centrándote en los códigos en XML, y te encuentres el siguiente código:

```xml
<!-- errata de escritura: <?xmlversion=”1.0″ encoding=”uft-8″?> ->
" xmlversion=”1.0″ " está junto tendría que estar separado ->
xml version=”1.0″ -->
<?xml version="1.0" encoding="UTF-8"?>
<productos>
  <articulo>
    <nombre>Refresco 1LT</nombre>
    <precio>1.25</precio>
  </articulo>
  <articulo>
    <nombre>Agua 1LT</nombre>
    <precio>0.85</precio>
  </articulo>
</productos>
```

1.  Indica el nombre de las etiquetas, de los elementos y de los atributos.

2.  Los elementos de un documento XML establecen una jerarquía para estructurar el contenido de este. A partir del documento XML anterior, obten su forma jerárquica.

## Introducción

En esta tarea se analiza un documento XML que contiene una lista de productos. A partir del código del enunciado, se identifican sus etiquetas, elementos y posibles atributos. Después se representa la jerarquía del documento y se muestra una versión del XML con la declaración corregida.

## 1. Identificación de etiquetas, elementos y atributos

> Indica el nombre de las etiquetas, de los elementos y de los atributos.

La siguiente tabla muestra qué etiquetas aparecen en el fragmento y qué contenido guarda cada elemento. También se comprueba si alguna etiqueta de apertura incluye atributos y se explica la función de la declaración XML.

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 25%" />
<col style="width: 55%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Concepto</strong></th>
<th><strong>Definición</strong></th>
<th><strong>Identificación</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Etiqueta</strong></td>
<td>Marca que indica dónde empieza o termina un elemento.</td>
<td><p><strong>Etiquetas apertura:</strong><br />
&lt;productos&gt;</p>
<p>&lt;articulo&gt;</p>
<p>&lt;nombre&gt;</p>
<p>&lt;precio&gt;</p>
<p><strong>Etiquetas cierre:</strong><br />
&lt;/productos&gt;<br />
&lt;/nombre&gt;<br />
&lt;/precio&gt;</p>
<p>&lt;/articulo&gt;</p></td>
</tr>
<tr class="even">
<td rowspan="3"><strong>Elemento</strong></td>
<td rowspan="3">Unidad formada por las etiquetas y el contenido que encierran.</td>
<td><p><strong>Elemento productos:</strong><br />
&lt;productos&gt;</p>
<p><em>&lt;articulo&gt;</em></p>
<p><em>&lt;nombre&gt;Refresco 1LT&lt;/nombre&gt;</em></p>
<p><em>&lt;precio&gt;1.25&lt;/precio&gt;</em></p>
<p><em>&lt;/articulo&gt;</em></p>
<p><em>&lt;articulo&gt;</em></p>
<p><em>&lt;nombre&gt;Agua 1LT&lt;/nombre&gt;</em></p>
<p><em>&lt;precio&gt;0.85&lt;/precio&gt;</em></p>
<p><em>&lt;/articulo&gt;</em><br />
&lt;/productos&gt;</p>
<p><strong>Contenido productos:</strong></p>
<p>&lt;articulo&gt;</p>
<p>&lt;nombre&gt;Refresco 1LT&lt;/nombre&gt;</p>
<p>&lt;precio&gt;1.25&lt;/precio&gt;</p>
<p>&lt;/articulo&gt;</p>
<p>&lt;articulo&gt;</p>
<p>&lt;nombre&gt;Agua 1LT&lt;/nombre&gt;</p>
<p>&lt;precio&gt;0.85&lt;/precio&gt;</p>
<p>&lt;/articulo&gt;</p></td>
</tr>
<tr class="odd">
<td><p><strong>Elemento articulo:</strong></p>
<p>&lt;articulo&gt;</p>
<p><em>&lt;nombre&gt;Refresco 1LT&lt;/nombre&gt;</em></p>
<p><em>&lt;precio&gt;1.25&lt;/precio&gt;</em></p>
<p>&lt;/articulo&gt;</p>
<p><strong>Contenido articulo:</strong></p>
<p>&lt;nombre&gt;Refresco 1LT&lt;/nombre&gt;</p>
<p>&lt;precio&gt;1.25&lt;/precio&gt;</p></td>
</tr>
<tr class="even">
<td><p><strong>Elemento articulo:</strong></p>
<p>&lt;articulo&gt;</p>
<p><em>&lt;nombre&gt;Agua 1LT&lt;/nombre&gt;</em></p>
<p><em>&lt;precio&gt;0.85&lt;/precio&gt;</em></p>
<p>&lt;/articulo&gt;</p>
<p><strong>Contenido articulo:</strong></p>
<p>&lt;nombre&gt;Agua 1LT&lt;/nombre&gt;</p>
<p>&lt;precio&gt;0.85&lt;/precio&gt;</p></td>
</tr>
</tbody>
</table>

… Continuación tabla …

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 25%" />
<col style="width: 55%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Concepto</strong></th>
<th><strong>Definición</strong></th>
<th><strong>Identificación</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td rowspan="4"><strong>Elemento</strong></td>
<td rowspan="4">Unidad formada por las etiquetas y el contenido que encierran.</td>
<td><p><strong>Elemento nombre:</strong></p>
<p>&lt;nombre&gt;Refresco 1LT&lt;/nombre&gt;</p>
<p><strong>Contenido nombre:</strong></p>
<p>Refresco 1LT</p></td>
</tr>
<tr class="even">
<td><p><strong>Elemento precio</strong></p>
<p>&lt;precio&gt;1.25&lt;/precio&gt;<br />
<strong>Contenido precio:</strong></p>
<p>1.25</p></td>
</tr>
<tr class="odd">
<td><p><strong>Elemento nombre:</strong></p>
<p>&lt;nombre&gt;Agua 1LT&lt;/nombre&gt;</p>
<p><strong>Contenido nombre:</strong></p>
<p>Agua 1LT</p></td>
</tr>
<tr class="even">
<td><p><strong>Elemento precio</strong></p>
<p>&lt;precio&gt;0.85&lt;/precio&gt;</p>
<p><strong>Contenido precio:</strong></p>
<p>0.85</p></td>
</tr>
<tr class="odd">
<td><strong>Atributo</strong></td>
<td>Dato adicional que se escribe dentro de la etiqueta de apertura con la forma nombre="valor".</td>
<td>En el código no observamos ningún atributo en las etiquetas. Por ejemplo: la etiqueta &lt;articulo&gt; solo contiene el nombre. Si fuera &lt;articulo codigo="A01"&gt;, codigo sería un atributo.</td>
</tr>
</tbody>
</table>

*Ningún elemento del ejemplo tiene atributos. En la declaración XML, versión indica la versión del lenguaje y encoding indica la codificación de caracteres.*

## 2. Jerarquía del documento XML

> Los elementos de un documento XML establecen una jerarquía para estructurar el contenido de este. A partir del documento XML anterior, obten su forma jerárquica.

El siguiente esquema muestra cómo se organizan los datos en tres niveles. productos es el elemento raíz y contiene dos elementos \<articulo\>. Cada artículo tiene sus propios elementos \<nombre\> y \<precio\>.

**La jerarquía sería:**

1.  productos

    1.  articulo

        1.  nombre (Refresco 1LT)

        2.  precio (1.25)

    2.  articulo

        1.  nombre (Agua 1LT)

        2.  precio (0.85)

La sangría permite ver con más claridad la jerarquía de los elementos:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<productos>
  <articulo>
    <nombre>Refresco 1LT</nombre>
    <precio>1.25</precio>
  </articulo>
  <articulo>
    <nombre>Agua 1LT</nombre>
    <precio>0.85</precio>
  </articulo>
</productos>
```

## 3. Código XML y DTD interna

En esta versión se plantea una declaración XML y se utiliza la sangría para que se vea qué elementos están dentro de otros. Como ampliación, se incluye una DTD interna que define la estructura de la lista y establece que cada artículo contiene primero un nombre y después un precio.

```xml
<?xml version=”1.0″ encoding=”uft-8″?>
<!DOCTYPE productos [
<!ELEMENT productos (articulo*)>
<!ELEMENT articulo (nombre, precio)>
<!ELEMENT nombre (#PCDATA)>
<!ELEMENT precio (#PCDATA)>
]>
<productos>
  <articulo>
    <nombre>Refresco 1LT</nombre>
    <precio>1.25</precio>
  </articulo>
  <articulo>
    <nombre>Agua 1LT</nombre>
    <precio>0.85</precio>
  </articulo>
</productos>
```

## Conclusión

El fragmento muestra cómo XML permite agrupar datos que están relacionados. En este caso, cada articulo reúne el nombre y el precio de un producto dentro de una misma lista. Representar la estructura como un árbol ayuda a ver de qué elemento depende cada dato. La DTD permite expresar esa misma estructura mediante reglas que se pueden comprobar.

## Bibliografía

- CESUR. (s. f.). UD03. Manipulación de documentos web. Apuntes del módulo Lenguaje de Marcas y Sistemas de Gestión de la Información, especialmente los apartados 2 y 3.

- World Wide Web Consortium (W3C). (2008). Extensible Markup Language (XML) 1.0 (Fifth Edition). Referencia para la declaración XML y la DTD. Especificación XML 1.0. w3.org

- Abrirllave.com. (s. f.). Tutorial de XML. Explicaciones y ejemplos de elementos, atributos y sintaxis. Tutorial de XML.

- OpenAI. (2026). *ChatGPT* \[asistente de IA\]. Apoyo para resolución de dudas y revisión de redacción. <https://chatgpt.com/>

- Copilot: Microsoft. (2026). *Microsoft Copilot* \[asistente de IA\]. <https://copilot.microsoft.com/>, revisión de ortografía y gramática.
