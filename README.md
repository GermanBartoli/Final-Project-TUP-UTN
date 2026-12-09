# Nona Mafalda · Gestión comercial

**Proyecto final de la Tecnicatura Universitaria en Programación: gestión de productos, stock, clientes, empleados, ventas y consultas con Java Swing y SQL Server.**

![Tecnología · Java + SQL Server](https://img.shields.io/badge/Tecnolog%C3%ADa-Java%20%2B%20SQL%20Server-34465A?style=flat-square)
[![Repositorio](https://img.shields.io/badge/GitHub-GermanBartoli-181717?logo=github)](https://github.com/GermanBartoli/Final-Project-TUP-UTN)

[Empezar](#primeros-pasos) · [Mapa del repositorio](#mapa-del-repositorio) · [Autoría](#autoría-de-esta-documentación)

![Guía visual: Nona Mafalda · Gestión comercial](docs/readme/guia.svg)

*Esquema de orientación; no representa una captura de la aplicación.*

## Primeros pasos

1. Leé el manual local `Manual-de-Usuario(c).pdf` para conocer las pantallas y el circuito de trabajo.
2. Abrí `NonaMafalda/` como proyecto de NetBeans. El entorno documentado originalmente es NetBeans 11.3, JDK 13 y SQL Server 2019.
3. Prepará una base local de práctica y revisá la conexión JDBC antes de iniciar. Recorré productos y clientes antes de registrar una venta.

## Entorno de aprendizaje

Este repositorio conserva ejercicios y versiones de su etapa de estudio. Revisá los archivos de proyecto para preparar el SDK, runtime o servidor correspondiente; esta actualización del README no migra dependencias ni acredita una ejecución reciente de todos los ejemplos.

## Indice

- [Descripción](#descripción)
- [Manual de Usuario](#manual-de-usuario)
- [Duración del Proyecto](#duración-del-proyecto)
- [Imagenes](#imagenes)

## Descripción
El Sistema tiene como objetivo brindar información al empleado para gestionar los
productos con su stock, los clientes, usuarios, empleados y sus horarios. También es posible
realizar consultas para saber que productos vencieron o están por vencer, los productos con
poco stock o sin, la cantidad vendida y total recaudado por producto por día y el total
recaudado por día.

El programa está escrito en lenguaje Java manipulando en el entorno Apache
Netbeans 11.3 acompañado de la herramienta JDK 13, utilizando como biblioteca principal
Swing y utilizando como patrón de arquitectura de software el MVC. La conexión con la base
de datos se logra a través del driver mssql-jdbc-8.2.0.jre13 en donde la misma está
programada en lenguaje Transact - SQL utilizando como motor Microsoft SQL Server 2019 y
manipulandola con Microsoft SQL Server Management Studio 2018.

## Manual de Usuario

- [Manual de Usuario](https://drive.google.com/file/d/1dSotDc36U6yqr31H7dgWhh0R8rMgIPoT/view?usp=share_link) - Manual-de-Usuario(c).pdf

[![Manual de Usuario Imagen](https://user-images.githubusercontent.com/53313625/181866795-3b44019a-9b86-4314-97ec-fc5f44926a7b.png)](https://drive.google.com/file/d/1dSotDc36U6yqr31H7dgWhh0R8rMgIPoT/view?usp=share_link)

<!--

- [Manual de Usuario](https://github.com/bartoligerman497/Proyecto-Final-TUP-UTN/blob/main/Manual-de-Usuario(c).pdf) - Manual-de-Usuario(c).pdf

[![Manual de Usuario Imagen](https://user-images.githubusercontent.com/53313625/181866795-3b44019a-9b86-4314-97ec-fc5f44926a7b.png)](https://github.com/bartoligerman497/Proyecto-Final-TUP-UTN/blob/main/Manual-de-Usuario(c).pdf)

-->

## Duración del Proyecto

Fecha Inicio: 24/04/2020

Fecha Fin: 21/07/2020

- 2 meses

## Imagenes

![Login](https://user-images.githubusercontent.com/53313625/173908657-5e5e7988-0e3a-4b63-83ab-49dd34b08471.png)

![Inicio](https://user-images.githubusercontent.com/53313625/173908714-4ff3c9e0-1f6c-4e3b-956e-1cd184eb38cc.png)

![Facturación - Nueva Venta](https://user-images.githubusercontent.com/53313625/181867304-243df5f9-3866-4b06-ae30-e0bcb54c351f.png)

![Facturación - Ver Facturas de Clientes](https://user-images.githubusercontent.com/53313625/181867305-1117d350-9d86-4fec-b8d4-cf3bdf066ccb.png)

![Producto](https://user-images.githubusercontent.com/53313625/181867310-86cbb9ea-0f71-4ded-98ad-86bd842424e0.png)

![Stock](https://user-images.githubusercontent.com/53313625/181867311-41fcfa48-8dfa-4f1e-b8d8-c4996b12c602.png)

![Cliente](https://user-images.githubusercontent.com/53313625/181867300-388ddb59-5aee-4ec6-b4cc-69b5a6112bd3.png)

![Empleado](https://user-images.githubusercontent.com/53313625/181867303-9b4d5f3c-898f-4abc-8f93-b74930606e0f.png)

![Horarios](https://user-images.githubusercontent.com/53313625/181867306-c430f178-6b0c-4cbd-8cfc-716861776968.png)

![Consultas](https://user-images.githubusercontent.com/53313625/181867302-d6bd6eca-b6c2-489a-a396-6ded6c4a9a14.png)

![Otros - Forma de Pago](https://user-images.githubusercontent.com/53313625/181867307-53f7593e-259d-4400-9c90-368ea772e0ff.png)

![Otros - Marca](https://user-images.githubusercontent.com/53313625/181867308-ebc33290-c3e0-4b85-b8c3-06fe05429fd5.png)

![Otros - Tipo Producto](https://user-images.githubusercontent.com/53313625/181867309-9aa0612a-cf1a-4dcc-bd1e-94b68e00282f.png)

![Usuario - Cambiar Nombre](https://user-images.githubusercontent.com/53313625/181867313-fcb3427b-a850-4552-ad05-4270e607de67.png)

![Usuario - Cambiar Contraseña](https://user-images.githubusercontent.com/53313625/181867312-6e348ee3-d761-4105-a18f-9c94858a03f4.png)

![Base_Datos_PPS](https://user-images.githubusercontent.com/53313625/181867243-bd3e6829-3fe2-4cb2-8f24-a1d327e590ef.png)

> MIT License - Copyright (c) 2022 German Bartoli

## Mapa del repositorio

- [LICENSE](<LICENSE>)

## Autoría de esta documentación

Repositorio mantenido por [Germán Bartoli](https://github.com/GermanBartoli). Guía revisada y actualizada con **Codex**, coautor de esta actualización documental. Los autores, colaboradores, licencias y recursos de terceros conservan sus créditos originales.

Los commits de esta revisión incluyen `Co-authored-by: Codex <noreply@openai.com>`; esta atribución no modifica la autoría del historial anterior.

<!-- firma-german-bartoli -->
<p align="center">
  <a href="https://germanbartoli.pages.dev/">
    <img src="docs/autor/german-bartoli.webp" alt="German Bartoli — Developer" width="96" height="96" /><br />
    Hecho por Germán Bartoli · Ver portfolio
  </a>
</p>
