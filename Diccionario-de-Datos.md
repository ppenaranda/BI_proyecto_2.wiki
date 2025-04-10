### **Diccionario General de Datos (Markdown)**  

<html>
<body>
<!--StartFragment-->
Variable | Tipo | Descripción | Bases de Datos | Notas
-- | -- | -- | -- | --
ANO | Entero | Año de registro (formato: 2023). | Todas | —
MES | Texto/Entero | Mes del registro ("ENERO" o 1). | Cobertura_valle_2022_2023 | En otras, puede estar implícito.
CODEP / COD. DPTO | Texto | Código DANE del departamento (ej: "76"). | Cobertura_valle_2022_2023, Departamental_2007 | Equivalente a "CODEP".
DEPARTAMENTO | Texto | Nombre del departamento. | Todas | Usar nombres oficiales DANE.
COD. MUNICIPIO | Texto | Código DANE del municipio (ej: "76020"). | Cobertura_valle_2022_2023, Municipal_2007_2010 | En algunas, aparece como "CODIGO".
MUNICIPIO | Texto | Nombre del municipio. | Cobertura_valle_2022_2023, Municipal_2007_2010 | —
GRUPO POBLACIONAL | Texto | Segmento objetivo (ej: "DOS MESES"). | Cobertura_valle_2022_2023 | No disponible en otras bases.
BIOLÓGICO | Texto | Vacuna aplicada (ej: "BCG"). | Cobertura_valle_2022_2023 | En otras bases, está separado por columnas.
META | Entero | Número planeado de dosis. | Cobertura_valle_2022_2023 | —
DOSIS APLICADAS | Entero | Dosis administradas en el período. | Cobertura_valle_2022_2023, Municipal_2007_2010 | En otras, se presentan como totales.
COBERTURA | Decimal | % de cobertura (dosis aplicadas / meta * 100). | Cobertura_valle_2022_2023 | En otras, aparece como "% BCG", etc.
<1 AÑO - POBLACIÓN | Entero | Niños menores de 1 año. | Departamental_2007, Municipal_2007_2010 | —
% VOP 3ras | Decimal | % cobertura 3ª dosis vacuna oral polio. | Departamental_2007 | Equivale a "POLIO 1ra" en Valle del Cauca.
% DPT 3ras | Decimal | % cobertura 3ª dosis vacuna DPT. | Departamental_2007 | —
% BCG | Decimal | % cobertura vacuna BCG. | Departamental_2007, Municipal_2007_2010 | —
% Hepatitis B | Decimal | % cobertura vacuna Hepatitis B. | Departamental_2007, Municipal_2007_2010 | —
1 AÑO - POBLACIÓN | Entero | Niños de 1 año. | Departamental_2007, Municipal_2007_2010 | —
% Triple Viral | Decimal | % cobertura vacuna Triple Viral. | Departamental_2007, Municipal_2007_2010 | —

<!--EndFragment-->
</body>
</html>

### **Notas Clave**  
1. **Estandarización geográfica:**  
   - Los códigos DANE (ej: "76" = Valle del Cauca) deben validarse para evitar errores en el ETL.  
2. **Variables equivalentes:**  
   - "BIOLOGICO" en la base del Valle del Cauca corresponde a columnas específicas en otras bases (ej: "% BCG").  
3. **Limitaciones:**  
   - No hay datos socioeconómicos directos.  
   - La granularidad temporal varía (datos mensuales solo en Valle del Cauca).  