/*
 * ============================================================================
 * UNIVERSIDAD DEL CAUCA - FACULTAD DE INGENIERIA ELECTRONICA Y TELECOMUNICACIONES
 * LABORATORIO INTRODUCCION A LA INFORMATICA
 *
 * PROYECTO: SISTEMA HIBRIDO DE ORIENTACION VOCACIONAL Y PROYECTO DE VIDA (V2)
 * Archivo: DPerafanJeanQuinteroJuan_Innovacion.c
 * Autores: Jean Carlos Perafan Hoyos & Juan David Quintero Quimboa
 * Estandar: C99 (compatible con ZinjaI / GCC -std=c99 -Wall -Wextra)
 *
 * REFERENCIAS TEORICAS Y NORMATIVAS BASE:
 * - Savickas, M. L. (2012). Life design: A paradigm for career intervention in
 *   the 21st century. Journal of Counseling & Development, 90(1), 13-19.
 * - Savickas, M. L., & Porfeli, E. J. (2012). Career Adapt-Abilities Scale
 *   (CAAS). Journal of Vocational Behavior, 80(3), 661-673.
 * - Congreso de Colombia. Ley 1581 de 2012 (Proteccion de Datos Personales).
 * - Congreso de Colombia. Ley 2307 de 2023 y Decreto 2271 de 2023 (Politica
 *   de Gratuidad en la Matricula en Instituciones de Educacion Superior Publicas).
 *
 * NOTA DE CODIFICACION:
 * Las cadenas mostradas en consola usan ASCII estandar (sin tildes ni signos
 * de apertura) para evitar corrupcion de caracteres en la consola de Windows
 * (ZinjaI / MinGW). El analizador lexico normaliza tildes UTF-8 si el usuario
 * las ingresa en sus respuestas.
 * ============================================================================
 */

#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ============================================================================
 * CONSTANTES DEL SISTEMA (SIN NUMEROS MAGICOS)
 * ============================================================================ */
#define MAX_OPCIONES 3
#define NUM_AREAS 5
#define NUM_CAAS 4
#define NUM_ANSIEDAD 3
#define NUM_RAICES_AREA 10

#define EDAD_MIN 10
#define EDAD_MAX 80
#define EDAD_MAYORIA 18
#define EDAD_ADAPTACION_LENGUAJE 14
#define SEMESTRE_MIN 1
#define SEMESTRE_MAX 12
#define LIKERT_MIN 1
#define LIKERT_MAX 5
#define PROMEDIO_MIN 1.0f
#define PROMEDIO_MAX 5.0f

/* Pesos del modelo de afinidad ponderada (escala real 0.0 a 100.0) */
#define PESO_INTERES_CON_NARRATIVA 0.40f
#define PESO_AUTOEFICACIA_CON_NARRATIVA 0.40f
#define PESO_NARRATIVA_LEXICA 0.20f
#define PESO_INTERES_SIN_NARRATIVA 0.50f
#define PESO_AUTOEFICACIA_SIN_NARRATIVA 0.50f
#define MAX_COINCIDENCIAS_LEXICAS 4.0f

/* Umbrales del semaforo de acompanamiento (exhaustivo, sin huecos) */
#define UMBRAL_ADAPTABILIDAD_ALTA 3.75f
#define UMBRAL_ADAPTABILIDAD_BAJA 2.50f
#define UMBRAL_ANSIEDAD_ALTA 3.50f
#define UMBRAL_ANSIEDAD_MEDIA 2.50f

/* Umbrales orientativos internos para promedio academico (escala 1.0 a 5.0) */
#define UMBRAL_PROMEDIO_MERITO 4.20f
#define UMBRAL_PROMEDIO_REFUERZO 3.50f

/* Archivos de persistencia */
#define ARCHIVO_EXPEDIENTE_TXT "Expediente_Vocacional_Reciente.txt"
#define ARCHIVO_HISTORIAL_CSV "historial_orientacion.csv"

/* ============================================================================
 * TABLAS GLOBALES CONSTANTES (UNICA FUENTE DE VERDAD)
 * ============================================================================ */
static const char *NOMBRES_AREAS[NUM_AREAS] = {
    "Ingenieria de Sistemas, Software, Datos e Inteligencia Artificial",
    "Ciencias de la Salud, Medicina, Enfermeria y Biotecnologia",
    "Ciencias Sociales, Derecho, Comunicacion y Docencia",
    "Artes, Diseno Digital, Multimedia y Creacion Visual",
    "Ciencias Economicas, Administracion, Logistica y Negocios"
};

static const char *COMPETENCIAS_AREAS[NUM_AREAS] = {
    "Logica formal, estructuras de datos, programacion (C/Python) y bases de datos",
    "Biologia humana, bioetica, protocolos de cuidado y escucha activa",
    "Lectura critica, argumentacion juridica/social, pedagogia y etica publica",
    "Composicion visual, narrativa interactiva, diseno grafico y produccion digital",
    "Gestion financiera, formulacion de proyectos, economia y administracion"
};

static const char *CARRERAS_SUGERIDAS[NUM_AREAS] = {
    "Ing. de Sistemas, Ciencia de Datos, Ing. Electronica, Desarrollo de Software",
    "Medicina, Enfermeria, Fisioterapia, Biologia, Biotecnologia",
    "Derecho, Psicologia, Licenciaturas, Comunicacion Social, Trabajo Social",
    "Diseno Grafico, Artes Plasticas, Produccion Multimedia, Arquitectura",
    "Administracion de Empresas, Economia, Contaduria, Ing. Industrial"
};

static const char *INTERES_TEORICO_AREAS[NUM_AREAS] = {
    "Logica abstracta, programacion, computacion y resolucion de problemas con tecnologia",
    "Ciencias biologicas, cuidado humano, prevencion y bienestar en salud",
    "Analisis social, leyes, ensenanza, comunicacion y trabajo comunitario",
    "Expresion artistica, diseno visual, musica, animacion y creacion multimedia",
    "Organizacion de proyectos, finanzas, economia, liderazgo y emprendimiento"
};

static const char *AUTOEFICACIA_PRACTICA_AREAS[NUM_AREAS] = {
    "Confianza para dividir un problema en pasos logicos o aprender a programar",
    "Confianza para actuar con calma y rigor en tareas de cuidado o laboratorio",
    "Confianza para redactar argumentos, exponer ideas o mediar en grupos",
    "Confianza para disenar piezas visuales, historias o propuestas creativas",
    "Confianza para planear presupuestos, metas y recursos de un proyecto"
};

static const char *RAICES_LEXICAS[NUM_AREAS][NUM_RAICES_AREA] = {
    { "program", "softw", "comput", "sistem", "tecnolog", "codigo", "robot", "matemat", "videojueg", "ingenier" },
    { "salud", "medic", "enferm", "biolog", "hospital", "anatom", "curar", "pacient", "quimic", "clin" },
    { "derech", "social", "docen", "ensen", "psicolog", "comunic", "ley", "histori", "comunid", "ayudar" },
    { "arte", "disen", "dibuj", "music", "pintur", "fotograf", "cine", "animac", "creativ", "escrit" },
    { "finanz", "admin", "empre", "negoc", "econom", "contab", "mercad", "lider", "gerenc", "dinero" }
};

/* ============================================================================
 * ESTRUCTURAS DE DATOS DEL EXPEDIENTE VOCACIONAL
 * ============================================================================ */
typedef struct {
    int aceptaParticipar;
    int autorizacionAcudiente;
    char nombreAcudiente[100];
    int autorizaGuardarArchivos;
} Consentimiento;

typedef struct {
    char nombreEstudiante[100];
    int edad;
    int semestre;
    char institucionEducativa[150];
    char fechaAplicacion[30];
    char orientador[100];
    char modalidad; /* 'I' = Individual, 'G' = Grupal */
} DatosGenerales;

typedef struct {
    char admiro[MAX_OPCIONES][200];
    char admirar[MAX_OPCIONES][250];
    char parecer[250];
    char diferencia[250];

    char canales[MAX_OPCIONES][150];
    char favorito[100];
    char tema[150];
    char contenidoEvitado[150];
    char canalPropio[200];

    char historia[150];
    char trama[250];
    char personaje[200];
    char conexionVida[200];

    char lema[120];
    char origenLema[100];
    char significadoLema[180];
    char momentoLema[180];

    char tituloRecuerdo[MAX_OPCIONES][80];
    char recuerdo[MAX_OPCIONES][220];
    char sentir[MAX_OPCIONES][60];

    char materiaFav[MAX_OPCIONES][80];
    char motivoFav[MAX_OPCIONES][150];
    char materiaMenos[MAX_OPCIONES][80];
    char motivoMenos[MAX_OPCIONES][150];

    char actividadesLibres[200];
    char talentoDistinto[150];

    char yoSoy[200];
    char retoResolver[200];
    char carrerasExploradas[MAX_OPCIONES][80];
    char accionDosSemanas[200];
} EntrevistaNarrativa;

typedef struct {
    int estrato;             /* 0 = Sin estrato / rural, 1..6 */
    char sisbenGrupo;        /* 'A', 'B', 'C', 'D', 'N' (No sabe/No aplica) */
    int grupoPoblacional;    /* 1=Ninguno/No indica, 2=Indigena, 3=NARP, 4=Rrom, 5=Victima */
    int tipoIES;             /* 1=Publica, 2=Privada, 3=Aun no decide */
    float promedioEscala5;   /* Escala colombiana 1.0 a 5.0 */
    int conectividad;        /* 1=Baja/Rural, 2=Media, 3=Alta */
} DatosSocioeconomicos;

typedef struct {
    int puntajesCAAS[NUM_CAAS];
    float promedioCAAS;

    int itemsAnsiedad[NUM_ANSIEDAD];
    float promedioAnsiedad;
    int familiaridadIA;

    int nivelInteres[NUM_AREAS];
    int nivelAutoeficacia[NUM_AREAS];
    int coincidenciasLexicas[NUM_AREAS];
    char raicesEncontradas[NUM_AREAS][160];
    float afinidadAreas[NUM_AREAS];
    int rankingAreas[NUM_AREAS];
    int usoNarrativaEnCalculo;

    char semaforo[16];

    /* Banderas explicitas de estado (evitan confundir ceros con resultados) */
    int entrevistaCompletada;
    int caasCompletado;
    int ansiedadCompletada;
    int aptitudesCompletadas;
    int socioeconomicoCompletado;
} ResultadosEvaluacion;

typedef struct {
    Consentimiento consent;
    DatosGenerales datos;
    EntrevistaNarrativa narrativa;
    DatosSocioeconomicos socio;
    ResultadosEvaluacion res;
} ExpedienteVocacional;

/* ============================================================================
 * PROTOTIPOS DE FUNCIONES
 * ============================================================================ */

/* Utilidades de entrada segura (sin scanf, inmunes a buffer overflow y EOF) */
static int leerLineaSegura(char *dst, size_t tam);
static int leerTexto(const char *prompt, char *dst, size_t tam, int permitirVacio);
static int leerEnteroRango(const char *prompt, int min, int max, int *salida);
static int leerFloatRango(const char *prompt, float min, float max, float *salida);
static int leerSiNo(const char *prompt, int *salida);
static int leerModalidad(const char *prompt, char *salida);
static int leerGrupoSisben(const char *prompt, char *salida);

/* Utilidades de texto y CSV */
static void normalizarTextoBusqueda(const char *origen, char *destino, size_t tamDestino);
static void agregarAlCorpus(char *corpus, size_t tamCorpus, const char *texto);
static void limpiarParaCSV(const char *origen, char *destino, size_t tamDestino);
static const char *etiquetaGrupoPoblacional(int codigo);

/* Inicializacion y consentimiento */
void inicializarExpediente(ExpedienteVocacional *exp);
int capturarConsentimientoInicial(ExpedienteVocacional *exp);
int capturarDatosGenerales(ExpedienteVocacional *exp);
int confirmarConsentimientoPersistencia(ExpedienteVocacional *exp);

/* Modulo 1: Entrevista Narrativa (Savickas) */
int ejecutarEntrevistaLifeDesign(ExpedienteVocacional *exp);

/* Modulo 2: Adaptabilidad (inspirada en CAAS) y Ansiedad Vocacional */
int capturarAdaptabilidad(ExpedienteVocacional *exp);
void calcularAdaptabilidad(ExpedienteVocacional *exp);
void mostrarAdaptabilidad(const ExpedienteVocacional *exp);

int capturarAnsiedadYIA(ExpedienteVocacional *exp);
void calcularAnsiedadYSemaforo(ExpedienteVocacional *exp);
void mostrarAnsiedadYSemaforo(const ExpedienteVocacional *exp);

/* Modulo 3: Interes, Autoeficacia, Analisis Lexico y Motor Transparente */
int capturarInteresYAutoeficacia(ExpedienteVocacional *exp);
void analizarNarrativaLexica(ExpedienteVocacional *exp);
void calcularAfinidadYRanking(ExpedienteVocacional *exp);
void ordenarAreasPorAfinidad(const float afinidad[NUM_AREAS], int ranking[NUM_AREAS]);
void mostrarRecomendacionTransparente(const ExpedienteVocacional *exp);

/* Modulo 4: Viabilidad Socioeconomica y Politica de Gratuidad (Ley 2307 de 2023) */
int capturarDatosSocioeconomicos(ExpedienteVocacional *exp);
void mostrarAnalisisViabilidad(const ExpedienteVocacional *exp);

/* Modulo 5: Reporte Integral y Persistencia Real (.txt y .csv) */
void escribirReporteEnFlujo(FILE *out, const ExpedienteVocacional *exp);
int exportarExpedienteTXT(const ExpedienteVocacional *exp);
int registrarEnHistorialCSV(const ExpedienteVocacional *exp);
void consultarHistorialCSV(void);

/* ============================================================================
 * FUNCION PRINCIPAL
 * ============================================================================ */
int main(void) {
    ExpedienteVocacional exp;
    int opcionMenu = 0;
    int flujoActivo = 1;
    int archivosGuardados = 0;

    inicializarExpediente(&exp);

    printf("======================================================================\n");
    printf("   SISTEMA HIBRIDO DE ORIENTACION VOCACIONAL Y PROYECTO DE VIDA (V2)  \n");
    printf("   Entrevista Narrativa + Puntaje Ponderado Transparente + Persistencia\n");
    printf("======================================================================\n\n");

    if (!capturarConsentimientoInicial(&exp)) {
        printf("\n[Aviso]: Fin de entrada detectado. Cerrando el programa.\n");
        return 0;
    }

    if (!exp.consent.aceptaParticipar) {
        printf("\nHas decidido no participar. No se recolecto ni guardo ningun dato.\n");
        return 0;
    }

    if (!capturarDatosGenerales(&exp)) {
        printf("\n[Aviso]: Fin de entrada detectado. Cerrando sin guardar datos.\n");
        return 0;
    }

    if (!confirmarConsentimientoPersistencia(&exp)) {
        printf("\n[Aviso]: Fin de entrada detectado. Cerrando sin guardar datos.\n");
        return 0;
    }

    while (flujoActivo) {
        printf("\n======================================================================\n");
        printf("                         MENU PRINCIPAL                               \n");
        printf("======================================================================\n");
        printf("1. Ejecutar Sesion Completa Integral (Paso a Paso)\n");
        printf("2. Registrar Entrevista Narrativa 'Proyecto de Vida' (Savickas)\n");
        printf("3. Evaluar Adaptabilidad (Inspirada en CAAS) y Ansiedad Vocacional\n");
        printf("4. Evaluar Interes, Autoeficacia y Recomendacion Transparente\n");
        printf("5. Consultar Viabilidad Socioeconomica y Gratuidad (Ley 2307 de 2023)\n");
        printf("6. Generar Reporte Integral, Plan de 8 Semanas y Guardar Archivos\n");
        printf("7. Consultar Historial de Sesiones Guardadas (CSV)\n");
        printf("8. Salir del Programa\n");

        if (!leerEnteroRango("Seleccione una opcion (1-8): ", 1, 8, &opcionMenu)) {
            printf("\n[Aviso]: Fin de entrada (EOF) detectado. Cerrando sesion.\n");
            break;
        }

        switch (opcionMenu) {
            case 1:
                printf("\n>>> FASE 1/5: ENTREVISTA NARRATIVA (LIFE DESIGN) <<<\n");
                if (!ejecutarEntrevistaLifeDesign(&exp)) {
                    flujoActivo = 0;
                    break;
                }

                printf("\n>>> FASE 2/5: ADAPTABILIDAD Y ANSIEDAD VOCACIONAL <<<\n");
                if (!capturarAdaptabilidad(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAdaptabilidad(&exp);
                mostrarAdaptabilidad(&exp);

                if (!capturarAnsiedadYIA(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAnsiedadYSemaforo(&exp);
                mostrarAnsiedadYSemaforo(&exp);

                printf("\n>>> FASE 3/5: INTERES, AUTOEFICACIA Y RECOMENDACION <<<\n");
                if (!capturarInteresYAutoeficacia(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAfinidadYRanking(&exp);
                mostrarRecomendacionTransparente(&exp);

                printf("\n>>> FASE 4/5: VIABILIDAD SOCIOECONOMICA Y GRATUIDAD <<<\n");
                if (!capturarDatosSocioeconomicos(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                mostrarAnalisisViabilidad(&exp);

                printf("\n>>> FASE 5/5: REPORTE INTEGRAL Y PERSISTENCIA <<<\n");
                escribirReporteEnFlujo(stdout, &exp);
                if (exp.consent.autorizaGuardarArchivos) {
                    int okTxt = exportarExpedienteTXT(&exp);
                    int okCsv = registrarEnHistorialCSV(&exp);
                    if (okTxt && okCsv) {
                        archivosGuardados = 1;
                    }
                } else {
                    printf("[Privacidad]: No se generaron archivos locales por decision del usuario.\n");
                }
                break;

            case 2:
                if (!ejecutarEntrevistaLifeDesign(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                if (exp.res.aptitudesCompletadas) {
                    calcularAfinidadYRanking(&exp);
                    printf("[Info]: El puntaje por areas se actualizo integrando el analisis lexico.\n");
                }
                break;

            case 3:
                if (!capturarAdaptabilidad(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAdaptabilidad(&exp);
                mostrarAdaptabilidad(&exp);

                if (!capturarAnsiedadYIA(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAnsiedadYSemaforo(&exp);
                mostrarAnsiedadYSemaforo(&exp);
                break;

            case 4:
                if (!capturarInteresYAutoeficacia(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                calcularAfinidadYRanking(&exp);
                mostrarRecomendacionTransparente(&exp);
                break;

            case 5:
                if (!capturarDatosSocioeconomicos(&exp)) {
                    flujoActivo = 0;
                    break;
                }
                mostrarAnalisisViabilidad(&exp);
                break;

            case 6:
                if (!exp.res.entrevistaCompletada && !exp.res.aptitudesCompletadas && !exp.res.caasCompletado) {
                    printf("\n[Aviso]: Aun no has completado ningun modulo de evaluacion.\n");
                    printf("Ejecuta la Opcion 1 o completa al menos las Opciones 2, 3 o 4.\n");
                } else {
                    if (!exp.res.entrevistaCompletada || !exp.res.caasCompletado ||
                        !exp.res.ansiedadCompletada || !exp.res.aptitudesCompletadas) {
                        printf("\n[Nota]: Algunos modulos estan pendientes; el reporte mostrara\n");
                        printf("unicamente los resultados efectivamente evaluados.\n");
                    }
                    escribirReporteEnFlujo(stdout, &exp);
                    if (exp.consent.autorizaGuardarArchivos) {
                        int okTxt = exportarExpedienteTXT(&exp);
                        int okCsv = registrarEnHistorialCSV(&exp);
                        if (okTxt && okCsv) {
                            archivosGuardados = 1;
                        }
                    } else {
                        printf("[Privacidad]: Exportacion omitida (no autorizaste guardar archivos).\n");
                    }
                }
                break;

            case 7:
                consultarHistorialCSV();
                break;

            case 8:
                if (archivosGuardados) {
                    printf("\nSesion finalizada. Tus archivos quedaron guardados en:\n");
                    printf("  - %s\n", ARCHIVO_EXPEDIENTE_TXT);
                    printf("  - %s\n", ARCHIVO_HISTORIAL_CSV);
                } else {
                    printf("\nSesion finalizada. No se guardaron archivos en disco en esta ejecucion.\n");
                }
                flujoActivo = 0;
                break;
        }
    }

    return 0;
}

/* ============================================================================
 * UTILIDADES DE ENTRADA SEGURA
 * ============================================================================ */

static int leerLineaSegura(char *dst, size_t tam) {
    size_t len;
    int c;

    if (dst == NULL || tam == 0) {
        return 0;
    }
    if (fgets(dst, (int)tam, stdin) == NULL) {
        dst[0] = '\0';
        return 0;
    }

    len = strcspn(dst, "\n");
    if (dst[len] == '\n') {
        dst[len] = '\0';
    } else {
        while ((c = getchar()) != '\n' && c != EOF) {
            /* Limpia caracteres sobrantes que superaron el bufer */
        }
    }

    len = strlen(dst);
    if (len > 0 && dst[len - 1] == '\r') {
        dst[len - 1] = '\0';
    }
    return 1;
}

static int leerTexto(const char *prompt, char *dst, size_t tam, int permitirVacio) {
    size_t i;
    int tieneContenido;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(dst, tam)) {
            return 0;
        }
        if (permitirVacio) {
            return 1;
        }
        tieneContenido = 0;
        for (i = 0; dst[i] != '\0'; i++) {
            if (!isspace((unsigned char)dst[i])) {
                tieneContenido = 1;
                break;
            }
        }
        if (tieneContenido) {
            return 1;
        }
        printf("   [Error]: Este campo no puede quedar vacio. Intente nuevamente.\n");
    }
}

static int leerEnteroRango(const char *prompt, int min, int max, int *salida) {
    char linea[128];
    char *inicio;
    char *fin;
    long valor;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(linea, sizeof(linea))) {
            return 0;
        }

        inicio = linea;
        while (*inicio != '\0' && isspace((unsigned char)*inicio)) {
            inicio++;
        }
        if (*inicio == '\0') {
            printf("   [Error]: Entrada vacia. Ingrese un entero entre %d y %d.\n", min, max);
            continue;
        }

        valor = strtol(inicio, &fin, 10);
        while (*fin != '\0' && isspace((unsigned char)*fin)) {
            fin++;
        }
        if (*fin != '\0' || valor < min || valor > max) {
            printf("   [Error]: Ingrese un entero valido entre %d y %d.\n", min, max);
            continue;
        }

        *salida = (int)valor;
        return 1;
    }
}

static int leerFloatRango(const char *prompt, float min, float max, float *salida) {
    char linea[128];
    char *inicio;
    char *fin;
    size_t i;
    double valor;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(linea, sizeof(linea))) {
            return 0;
        }

        /* Permite coma decimal colombiana (ej. 4,2 -> 4.2) */
        for (i = 0; linea[i] != '\0'; i++) {
            if (linea[i] == ',') {
                linea[i] = '.';
            }
        }

        inicio = linea;
        while (*inicio != '\0' && isspace((unsigned char)*inicio)) {
            inicio++;
        }
        if (*inicio == '\0') {
            printf("   [Error]: Entrada vacia. Ingrese un numero entre %.1f y %.1f.\n", min, max);
            continue;
        }

        valor = strtod(inicio, &fin);
        while (*fin != '\0' && isspace((unsigned char)*fin)) {
            fin++;
        }
        if (*fin != '\0' || valor < (double)min || valor > (double)max) {
            printf("   [Error]: Ingrese un valor valido entre %.1f y %.1f.\n", min, max);
            continue;
        }

        *salida = (float)valor;
        return 1;
    }
}

static int leerSiNo(const char *prompt, int *salida) {
    char linea[64];
    char *p;
    char c;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(linea, sizeof(linea))) {
            return 0;
        }
        p = linea;
        while (*p != '\0' && isspace((unsigned char)*p)) {
            p++;
        }
        c = (char)toupper((unsigned char)*p);
        if (c == 'S') {
            *salida = 1;
            return 1;
        }
        if (c == 'N') {
            *salida = 0;
            return 1;
        }
        printf("   [Error]: Responda con S (Si) o N (No).\n");
    }
}

static int leerModalidad(const char *prompt, char *salida) {
    char linea[64];
    char *p;
    char c;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(linea, sizeof(linea))) {
            return 0;
        }
        p = linea;
        while (*p != '\0' && isspace((unsigned char)*p)) {
            p++;
        }
        c = (char)toupper((unsigned char)*p);
        if (c == 'I' || c == 'G') {
            *salida = c;
            return 1;
        }
        printf("   [Error]: Ingrese I (Individual) o G (Grupal).\n");
    }
}

static int leerGrupoSisben(const char *prompt, char *salida) {
    char linea[64];
    char *p;
    char c;

    for (;;) {
        printf("%s", prompt);
        if (!leerLineaSegura(linea, sizeof(linea))) {
            return 0;
        }
        p = linea;
        while (*p != '\0' && isspace((unsigned char)*p)) {
            p++;
        }
        c = (char)toupper((unsigned char)*p);
        if (c == 'A' || c == 'B' || c == 'C' || c == 'D' || c == 'N') {
            *salida = c;
            return 1;
        }
        printf("   [Error]: Ingrese A, B, C, D o N (No clasificado / No sabe).\n");
    }
}

/* ============================================================================
 * UTILIDADES DE PROCESAMIENTO DE TEXTO Y CSV
 * ============================================================================ */

static void normalizarTextoBusqueda(const char *origen, char *destino, size_t tamDestino) {
    size_t i = 0;
    size_t j = 0;

    if (tamDestino == 0) {
        return;
    }

    while (origen[i] != '\0' && j + 1 < tamDestino) {
        unsigned char c = (unsigned char)origen[i];
        if (c == 0xC3 && origen[i + 1] != '\0') {
            unsigned char sig = (unsigned char)origen[i + 1];
            char reemplazo = '\0';
            if (sig == 0xA1 || sig == 0x81) {
                reemplazo = 'a';
            } else if (sig == 0xA9 || sig == 0x89) {
                reemplazo = 'e';
            } else if (sig == 0xAD || sig == 0x8D) {
                reemplazo = 'i';
            } else if (sig == 0xB3 || sig == 0x93) {
                reemplazo = 'o';
            } else if (sig == 0xBA || sig == 0x9A || sig == 0xBC || sig == 0x9C) {
                reemplazo = 'u';
            } else if (sig == 0xB1 || sig == 0x91) {
                reemplazo = 'n';
            }
            if (reemplazo != '\0') {
                destino[j++] = reemplazo;
                i += 2;
                continue;
            }
        }
        destino[j++] = (char)tolower(c);
        i++;
    }
    destino[j] = '\0';
}

static void agregarAlCorpus(char *corpus, size_t tamCorpus, const char *texto) {
    size_t actual = strlen(corpus);
    if (actual + 2 >= tamCorpus) {
        return;
    }
    snprintf(corpus + actual, tamCorpus - actual, " %s", texto);
}

static void limpiarParaCSV(const char *origen, char *destino, size_t tamDestino) {
    size_t i = 0;
    size_t j = 0;

    if (tamDestino == 0) {
        return;
    }
    while (origen[i] != '\0' && j + 1 < tamDestino) {
        char c = origen[i];
        if (c == ',' || c == ';' || c == '"' || c == '\n' || c == '\r') {
            destino[j++] = ' ';
        } else {
            destino[j++] = c;
        }
        i++;
    }
    destino[j] = '\0';
}

static const char *etiquetaGrupoPoblacional(int codigo) {
    switch (codigo) {
        case 2: return "Poblacion Indigena";
        case 3: return "Comunidad Negra / Afrocolombiana / Raizal / Palenquera (NARP)";
        case 4: return "Poblacion Rrom";
        case 5: return "Victima del conflicto armado (RUV)";
        default: return "Ninguno / Prefiere no indicar";
    }
}

/* ============================================================================
 * INICIALIZACION, PRIVACIDAD Y DATOS GENERALES
 * ============================================================================ */

void inicializarExpediente(ExpedienteVocacional *exp) {
    int i;
    memset(exp, 0, sizeof(ExpedienteVocacional));
    exp->datos.modalidad = 'I';
    exp->socio.sisbenGrupo = 'N';
    exp->socio.grupoPoblacional = 1;
    exp->socio.tipoIES = 3;
    strcpy(exp->res.semaforo, "PENDIENTE");
    for (i = 0; i < NUM_AREAS; i++) {
        exp->res.rankingAreas[i] = i;
    }
}

int capturarConsentimientoInicial(ExpedienteVocacional *exp) {
    printf("--- AVISO DE PRIVACIDAD Y CONSENTIMIENTO INFORMADO (Ley 1581 de 2012) ---\n");
    printf("1. Esta herramienta tiene fines estrictamente educativos y orientativos.\n");
    printf("   NO constituye un diagnostico psicologico ni sustituye al orientador.\n");
    printf("2. Se solicitaran datos academicos, reflexiones personales y, de forma\n");
    printf("   opcional en el modulo de becas, informacion socioeconomica (estrato,\n");
    printf("   Sisben, promedio y pertenencia etnica).\n");
    printf("3. Ningun archivo se guarda en disco sin tu autorizacion expresa.\n\n");

    return leerSiNo("Aceptas participar de forma voluntaria en esta sesion? (S/N): ",
                    &exp->consent.aceptaParticipar);
}

int capturarDatosGenerales(ExpedienteVocacional *exp) {
    printf("\n--- 1. REGISTRO DE DATOS GENERALES ---\n");

    if (!leerTexto("Nombre completo del estudiante: ",
                   exp->datos.nombreEstudiante, sizeof(exp->datos.nombreEstudiante), 0)) {
        return 0;
    }
    if (!leerEnteroRango("Edad (10 a 80 anos): ", EDAD_MIN, EDAD_MAX, &exp->datos.edad)) {
        return 0;
    }
    if (!leerEnteroRango("Grado escolar o semestre universitario (1 a 12): ",
                         SEMESTRE_MIN, SEMESTRE_MAX, &exp->datos.semestre)) {
        return 0;
    }
    if (!leerTexto("Institucion educativa: ",
                   exp->datos.institucionEducativa, sizeof(exp->datos.institucionEducativa), 0)) {
        return 0;
    }
    if (!leerTexto("Fecha de hoy (DD/MM/AAAA): ",
                   exp->datos.fechaAplicacion, sizeof(exp->datos.fechaAplicacion), 0)) {
        return 0;
    }
    if (!leerTexto("Nombre del orientador(a): ",
                   exp->datos.orientador, sizeof(exp->datos.orientador), 0)) {
        return 0;
    }
    if (!leerModalidad("Modalidad de asesoria (I=Individual, G=Grupal): ",
                       &exp->datos.modalidad)) {
        return 0;
    }

    return 1;
}

int confirmarConsentimientoPersistencia(ExpedienteVocacional *exp) {
    printf("\n--- AUTORIZACION DE GUARDADO LOCAL (Ley 1581 de 2012) ---\n");
    if (exp->datos.edad < EDAD_MAYORIA) {
        printf("Al ser menor de %d anos, el almacenamiento local de datos personales\n",
               EDAD_MAYORIA);
        printf("requiere autorizacion de tu madre, padre o representante legal.\n");
        if (!leerSiNo("Cuentas con autorizacion de tu representante legal para guardar archivos? (S/N): ",
                      &exp->consent.autorizacionAcudiente)) {
            return 0;
        }
        if (exp->consent.autorizacionAcudiente) {
            if (!leerTexto("Nombre del representante legal / acudiente que autoriza: ",
                           exp->consent.nombreAcudiente, sizeof(exp->consent.nombreAcudiente), 0)) {
                return 0;
            }
            if (!leerSiNo("Deseas habilitar el guardado local (.txt y .csv) al generar el reporte? (S/N): ",
                          &exp->consent.autorizaGuardarArchivos)) {
                return 0;
            }
        } else {
            exp->consent.autorizaGuardarArchivos = 0;
            strcpy(exp->consent.nombreAcudiente, "No autorizado");
            printf("[Privacidad]: Modo solo pantalla activado. No se crearan archivos en disco.\n");
        }
    } else {
        exp->consent.autorizacionAcudiente = 1;
        strcpy(exp->consent.nombreAcudiente, "No aplica (mayor de edad)");
        if (!leerSiNo("Autorizas guardar tu expediente (.txt) y resumen en historial (.csv)? (S/N): ",
                      &exp->consent.autorizaGuardarArchivos)) {
            return 0;
        }
    }
    return 1;
}

/* ============================================================================
 * MODULO 1: ENTREVISTA CUALITATIVA NARRATIVA (LIFE DESIGN - SAVICKAS)
 * ============================================================================ */

int ejecutarEntrevistaLifeDesign(ExpedienteVocacional *exp) {
    int i;
    char prompt[128];
    EntrevistaNarrativa *n = &exp->narrativa;

    /* 2. Modelos a seguir */
    printf("\n=============================================\n");
    printf("------- 2. MODELOS A SEGUIR -----------------\n");
    printf("=============================================\n\n");

    for (i = 0; i < MAX_OPCIONES; i++) {
        if (exp->datos.edad < EDAD_ADAPTACION_LENGUAJE) {
            printf("Cuando eras pequeno(a), a que personaje admirabas mucho?\n");
            printf("(Piensa en series, videojuegos, superheroes o creadores de contenido)\n");
        } else {
            printf("Cuando eras pequeno(a), a quien admirabas mucho?\n");
            printf("(Puede ser alguien real como familiar, docente, lider o figura publica)\n");
        }
        snprintf(prompt, sizeof(prompt), "Persona/Personaje %d: ", i + 1);
        if (!leerTexto(prompt, n->admiro[i], sizeof(n->admiro[i]), 0)) return 0;

        if (!leerTexto("Por que lo admiras?: ", n->admirar[i], sizeof(n->admirar[i]), 0)) return 0;
        printf("\n");
    }

    if (!leerTexto("En que te gustaria parecerte hoy a alguno de ellos?: ",
                   n->parecer, sizeof(n->parecer), 0)) return 0;
    if (!leerTexto("En que se diferencian esos modelos de ti tal como eres ahora?: ",
                   n->diferencia, sizeof(n->diferencia), 0)) return 0;

    /* 3. Programas, canales y contenidos */
    printf("\n====================================================\n");
    printf("------- 3. PROGRAMAS, CANALES Y CONTENIDOS ---------\n");
    printf("====================================================\n\n");

    for (i = 0; i < MAX_OPCIONES; i++) {
        if (exp->datos.edad < EDAD_ADAPTACION_LENGUAJE) {
            printf("Que canal de YouTube, cuenta de TikTok, Twitch o videojuego sigues mas?\n");
        } else {
            printf("Que programa, podcast, revista o comunidad digital sigues con mas frecuencia?\n");
        }
        snprintf(prompt, sizeof(prompt), "Programa/Canal %d: ", i + 1);
        if (!leerTexto(prompt, n->canales[i], sizeof(n->canales[i]), 0)) return 0;
        printf("\n");
    }

    if (!leerTexto("De esos, cual es tu favorito?: ",
                   n->favorito, sizeof(n->favorito), 0)) return 0;
    if (!leerTexto("Que es lo que mas te atrae de el (tema, personas, formato)?: ",
                   n->tema, sizeof(n->tema), 0)) return 0;
    if (!leerTexto("Que tipo de contenido evitas o te aburre por completo?: ",
                   n->contenidoEvitado, sizeof(n->contenidoEvitado), 0)) return 0;
    if (!leerTexto("Si crearas tu propio programa, canal o comunidad, de que trataria?: ",
                   n->canalPropio, sizeof(n->canalPropio), 0)) return 0;

    /* 4. Historia, libro o pelicula favorita */
    printf("\n===================================================\n");
    printf("------- 4. HISTORIA, LIBRO O PELICULA FAVORITA ----\n");
    printf("===================================================\n\n");

    if (!leerTexto("Cuentame tu historia, libro, pelicula o serie favorita: ",
                   n->historia, sizeof(n->historia), 0)) return 0;
    if (!leerTexto("Resume brevemente la trama principal: ",
                   n->trama, sizeof(n->trama), 0)) return 0;
    if (!leerTexto("Que le pasa al personaje principal al inicio y como termina su viaje?: ",
                   n->personaje, sizeof(n->personaje), 0)) return 0;
    if (!leerTexto("Que parte de esa historia se parece a situaciones de tu propia vida?: ",
                   n->conexionVida, sizeof(n->conexionVida), 0)) return 0;

    /* 5. Dicho o lema favorito */
    printf("\n====================================\n");
    printf("------- 5. DICHO O LEMA FAVORITO ---\n");
    printf("====================================\n\n");

    if (!leerTexto("Tienes una frase, dicho o lema que te inspira?: ",
                   n->lema, sizeof(n->lema), 0)) return 0;
    if (!leerTexto("Donde lo escuchaste o de donde lo tomaste?: ",
                   n->origenLema, sizeof(n->origenLema), 0)) return 0;
    if (!leerTexto("Como explicarias su significado personal?: ",
                   n->significadoLema, sizeof(n->significadoLema), 0)) return 0;
    if (!leerTexto("En que momento de tu vida te ha servido o te servira?: ",
                   n->momentoLema, sizeof(n->momentoLema), 0)) return 0;

    /* 6. Recuerdos mas tempranos */
    printf("\n=======================================\n");
    printf("------- 6. RECUERDOS MAS TEMPRANOS ----\n");
    printf("=======================================\n\n");

    for (i = 0; i < MAX_OPCIONES; i++) {
        printf("Recuerdo de tu infancia (idealmente antes de los 6 o 7 anos):\n");
        snprintf(prompt, sizeof(prompt), "Titulo del recuerdo %d: ", i + 1);
        if (!leerTexto(prompt, n->tituloRecuerdo[i], sizeof(n->tituloRecuerdo[i]), 0)) return 0;
        if (!leerTexto("Que ocurrio en ese recuerdo?: ",
                       n->recuerdo[i], sizeof(n->recuerdo[i]), 0)) return 0;
        if (!leerTexto("Como te sentiste en ese momento?: ",
                       n->sentir[i], sizeof(n->sentir[i]), 0)) return 0;
        printf("\n");
    }

    /* 7. Materias escolares */
    printf("============================================\n");
    printf("------- 7. MATERIAS ESCOLARES --------------\n");
    printf("============================================\n\n");

    for (i = 0; i < MAX_OPCIONES; i++) {
        snprintf(prompt, sizeof(prompt), "Materia escolar favorita %d: ", i + 1);
        if (!leerTexto(prompt, n->materiaFav[i], sizeof(n->materiaFav[i]), 0)) return 0;
        if (!leerTexto("Por que te gusta?: ",
                       n->motivoFav[i], sizeof(n->motivoFav[i]), 0)) return 0;
        printf("\n");
    }

    for (i = 0; i < MAX_OPCIONES; i++) {
        snprintf(prompt, sizeof(prompt), "Materia escolar que menos te gusta %d: ", i + 1);
        if (!leerTexto(prompt, n->materiaMenos[i], sizeof(n->materiaMenos[i]), 0)) return 0;
        if (!leerTexto("Por que te disgusta?: ",
                       n->motivoMenos[i], sizeof(n->motivoMenos[i]), 0)) return 0;
        printf("\n");
    }

    /* 8. Actividades en tiempo libre */
    printf("============================================\n");
    printf("------- 8. ACTIVIDADES EN TIEMPO LIBRE -----\n");
    printf("============================================\n\n");

    if (!leerTexto("En que actividades te involucras voluntariamente en tu tiempo libre?: ",
                   n->actividadesLibres, sizeof(n->actividadesLibres), 0)) return 0;
    if (!leerTexto("En que actividad otros reconocen que tienes un talento diferencial?: ",
                   n->talentoDistinto, sizeof(n->talentoDistinto), 0)) return 0;

    /* 9. Cierre construccion proyecto de vida */
    printf("\n========================================================\n");
    printf("------- 9. CIERRE CONSTRUCCION DEL PROYECTO DE VIDA ----\n");
    printf("========================================================\n\n");

    if (!leerTexto("Completa tu frase identitaria: Yo soy alguien que... ",
                   n->yoSoy, sizeof(n->yoSoy), 0)) return 0;
    if (!leerTexto("Que reto o problema quieres ayudar a resolver con tu futura carrera?: ",
                   n->retoResolver, sizeof(n->retoResolver), 0)) return 0;

    for (i = 0; i < MAX_OPCIONES; i++) {
        snprintf(prompt, sizeof(prompt), "Carrera, programa u oficio a explorar (Opcion %d): ", i + 1);
        if (!leerTexto(prompt, n->carrerasExploradas[i], sizeof(n->carrerasExploradas[i]), 0)) return 0;
    }

    if (!leerTexto("Accion concreta que puedes realizar en las proximas 2 semanas: ",
                   n->accionDosSemanas, sizeof(n->accionDosSemanas), 0)) return 0;

    exp->res.entrevistaCompletada = 1;
    printf("\n[OK]: Entrevista narrativa registrada correctamente.\n");
    return 1;
}

/* ============================================================================
 * MODULO 2: ADAPTABILIDAD (INSPIRADA EN CAAS) Y ANSIEDAD VOCACIONAL
 * ============================================================================ */

int capturarAdaptabilidad(ExpedienteVocacional *exp) {
    printf("\n======================================================================\n");
    printf("   AUTOEVALUACION BREVE DE ADAPTABILIDAD VOCACIONAL                   \n");
    printf("   (Inspirada en las 4 dimensiones de Savickas & Porfeli, 2012;       \n");
    printf("    indicador exploratorio, no reemplaza la CAAS-SF de 12 items)      \n");
    printf("   Escala: 1 (Muy baja) a 5 (Muy alta fortaleza)                      \n");
    printf("======================================================================\n");

    if (!leerEnteroRango("1. PREOCUPACION (Pienso en mi futuro y planifico activamente) [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.puntajesCAAS[0])) return 0;
    if (!leerEnteroRango("2. CONTROL (Tomo mis propias decisiones y asumo responsabilidad) [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.puntajesCAAS[1])) return 0;
    if (!leerEnteroRango("3. CURIOSIDAD (Indago sobre distintas carreras, oficios y roles) [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.puntajesCAAS[2])) return 0;
    if (!leerEnteroRango("4. CONFIANZA (Creo en mi capacidad para superar obstaculos) [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.puntajesCAAS[3])) return 0;

    exp->res.caasCompletado = 1;
    return 1;
}

void calcularAdaptabilidad(ExpedienteVocacional *exp) {
    int suma = 0;
    int i;
    for (i = 0; i < NUM_CAAS; i++) {
        suma += exp->res.puntajesCAAS[i];
    }
    exp->res.promedioCAAS = (float)suma / (float)NUM_CAAS;
}

void mostrarAdaptabilidad(const ExpedienteVocacional *exp) {
    printf("\n>>> Promedio de Adaptabilidad (indicador breve): %.2f / 5.00 <<<\n",
           exp->res.promedioCAAS);
    if (exp->res.promedioCAAS >= UMBRAL_ADAPTABILIDAD_ALTA) {
        printf("Interpretacion: Nivel ALTO de recursos de adaptabilidad.\n");
    } else if (exp->res.promedioCAAS >= UMBRAL_ADAPTABILIDAD_BAJA) {
        printf("Interpretacion: Nivel MEDIO. Conviene fortalecer las dimensiones con puntaje <= 3.\n");
    } else {
        printf("Interpretacion: Nivel BAJO. Se recomienda acompanamiento vocacional cercano.\n");
    }
}

int capturarAnsiedadYIA(ExpedienteVocacional *exp) {
    printf("\n--- INDICADORES DE ANSIEDAD VOCACIONAL Y CONTEXTO DE IA ---\n");
    printf("(Escala: 1 = Nada / Muy bajo, 5 = Mucho / Muy alto)\n");

    if (!leerEnteroRango("1. Quanta ansiedad sientes por tu transicion a la universidad o al trabajo? [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.itemsAnsiedad[0])) return 0;
    if (!leerEnteroRango("2. Que tanto te preocupa el impacto de la automatizacion/IA en tu futura carrera? [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.itemsAnsiedad[1])) return 0;
    if (!leerEnteroRango("3. Que tanta dificultad sientes para decidir entre varias opciones vocacionales? [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.itemsAnsiedad[2])) return 0;
    if (!leerEnteroRango("4. Como evaluas tu familiaridad actual con herramientas digitales/IA? [1-5]: ",
                         LIKERT_MIN, LIKERT_MAX, &exp->res.familiaridadIA)) return 0;

    exp->res.ansiedadCompletada = 1;
    return 1;
}

void calcularAnsiedadYSemaforo(ExpedienteVocacional *exp) {
    int suma = 0;
    int i;

    for (i = 0; i < NUM_ANSIEDAD; i++) {
        suma += exp->res.itemsAnsiedad[i];
    }
    exp->res.promedioAnsiedad = (float)suma / (float)NUM_ANSIEDAD;

    /* Regla de semaforo exhaustiva (sin huecos) sin mezclar constructos:
     * - ROJO:     Ansiedad >= 3.50 O Adaptabilidad < 2.50
     * - VERDE:    Ansiedad <  2.50 Y Adaptabilidad >= 3.75
     * - AMARILLO: Todo caso intermedio (cubre 100% del espacio restante)
     */
    if (!exp->res.caasCompletado || !exp->res.ansiedadCompletada) {
        strcpy(exp->res.semaforo, "PENDIENTE");
    } else if (exp->res.promedioAnsiedad >= UMBRAL_ANSIEDAD_ALTA ||
               exp->res.promedioCAAS < UMBRAL_ADAPTABILIDAD_BAJA) {
        strcpy(exp->res.semaforo, "ROJO");
    } else if (exp->res.promedioAnsiedad < UMBRAL_ANSIEDAD_MEDIA &&
               exp->res.promedioCAAS >= UMBRAL_ADAPTABILIDAD_ALTA) {
        strcpy(exp->res.semaforo, "VERDE");
    } else {
        strcpy(exp->res.semaforo, "AMARILLO");
    }
}

void mostrarAnsiedadYSemaforo(const ExpedienteVocacional *exp) {
    printf("\n----------------------------------------------------------------------\n");
    printf("        RESUMEN DE ANSIEDAD PERCIBIDA Y SEMAFORO DE ALERTA            \n");
    printf("----------------------------------------------------------------------\n");
    printf("Ansiedad vocacional percibida (promedio 3 items) : %.2f / 5.00\n",
           exp->res.promedioAnsiedad);
    printf("Familiaridad con herramientas de IA (contextual) : %d / 5\n",
           exp->res.familiaridadIA);
    printf("Semaforo de acompanamiento                       : [%s]\n",
           exp->res.semaforo);

    if (strcmp(exp->res.semaforo, "ROJO") == 0) {
        printf("Accion sugerida: Se detecta ansiedad elevada o baja adaptabilidad.\n");
        printf("Se recomienda agendar sesion individual con el psicoorientador o\n");
        printf("bienestar estudiantil antes de tomar decisiones definitivas.\n");
    } else if (strcmp(exp->res.semaforo, "AMARILLO") == 0) {
        printf("Accion sugerida: En exploracion activa. Conviene realizar entrevistas\n");
        printf("informativas y seguimiento focalizado con el orientador.\n");
    } else if (strcmp(exp->res.semaforo, "VERDE") == 0) {
        printf("Accion sugerida: Condiciones favorables de claridad y manejo emocional\n");
        printf("para contrastar programas academicos y consolidar tu eleccion.\n");
    }
}

/* ============================================================================
 * MODULO 3: INTERES, AUTOEFICACIA, ANALISIS LEXICO Y PUNTAJE TRANSPARENTE
 * ============================================================================ */

int capturarInteresYAutoeficacia(ExpedienteVocacional *exp) {
    int i;

    printf("\n======================================================================\n");
    printf("   EVALUACION DE INTERES ACADEMICO Y AUTOEFICACIA POR AREA            \n");
    printf("   (Autopercepcion del estudiante en escala de 1=Muy bajo a 5=Muy alto)\n");
    printf("======================================================================\n");

    for (i = 0; i < NUM_AREAS; i++) {
        printf("\n[Area %d]: %s\n", i + 1, NOMBRES_AREAS[i]);
        printf("  Interes teorico: %s\n", INTERES_TEORICO_AREAS[i]);
        if (!leerEnteroRango("  -> Califica tu interes teorico (1 a 5): ",
                             LIKERT_MIN, LIKERT_MAX, &exp->res.nivelInteres[i])) {
            return 0;
        }
        printf("  Autoeficacia practica: %s\n", AUTOEFICACIA_PRACTICA_AREAS[i]);
        if (!leerEnteroRango("  -> Califica tu autoeficacia percibida (1 a 5): ",
                             LIKERT_MIN, LIKERT_MAX, &exp->res.nivelAutoeficacia[i])) {
            return 0;
        }
    }

    exp->res.aptitudesCompletadas = 1;
    return 1;
}

void analizarNarrativaLexica(ExpedienteVocacional *exp) {
    char corpusCrudo[4096];
    char corpusNorm[4096];
    int i, j;

    corpusCrudo[0] = '\0';
    for (i = 0; i < MAX_OPCIONES; i++) {
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.admiro[i]);
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.admirar[i]);
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.canales[i]);
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.materiaFav[i]);
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.motivoFav[i]);
        agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.carrerasExploradas[i]);
    }
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.favorito);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.tema);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.canalPropio);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.historia);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.actividadesLibres);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.talentoDistinto);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.yoSoy);
    agregarAlCorpus(corpusCrudo, sizeof(corpusCrudo), exp->narrativa.retoResolver);

    normalizarTextoBusqueda(corpusCrudo, corpusNorm, sizeof(corpusNorm));

    for (i = 0; i < NUM_AREAS; i++) {
        exp->res.coincidenciasLexicas[i] = 0;
        exp->res.raicesEncontradas[i][0] = '\0';

        for (j = 0; j < NUM_RAICES_AREA; j++) {
            if (strstr(corpusNorm, RAICES_LEXICAS[i][j]) != NULL) {
                size_t lenActual = strlen(exp->res.raicesEncontradas[i]);
                exp->res.coincidenciasLexicas[i]++;
                snprintf(exp->res.raicesEncontradas[i] + lenActual,
                         sizeof(exp->res.raicesEncontradas[i]) - lenActual,
                         "%s%s", (lenActual > 0 ? ", " : ""), RAICES_LEXICAS[i][j]);
            }
        }
    }
}

void ordenarAreasPorAfinidad(const float afinidad[NUM_AREAS], int ranking[NUM_AREAS]) {
    int i, j, temp;

    for (i = 0; i < NUM_AREAS; i++) {
        ranking[i] = i;
    }
    for (i = 0; i < NUM_AREAS - 1; i++) {
        for (j = i + 1; j < NUM_AREAS; j++) {
            if (afinidad[ranking[j]] > afinidad[ranking[i]]) {
                temp = ranking[i];
                ranking[i] = ranking[j];
                ranking[j] = temp;
            }
        }
    }
}

void calcularAfinidadYRanking(ExpedienteVocacional *exp) {
    int i;

    if (exp->res.entrevistaCompletada) {
        analizarNarrativaLexica(exp);
        exp->res.usoNarrativaEnCalculo = 1;
    } else {
        exp->res.usoNarrativaEnCalculo = 0;
        for (i = 0; i < NUM_AREAS; i++) {
            exp->res.coincidenciasLexicas[i] = 0;
            exp->res.raicesEncontradas[i][0] = '\0';
        }
    }

    for (i = 0; i < NUM_AREAS; i++) {
        /* Normalizacion exacta de [1, 5] -> [0.0, 100.0] */
        float pctInteres = ((float)(exp->res.nivelInteres[i] - LIKERT_MIN) /
                            (float)(LIKERT_MAX - LIKERT_MIN)) * 100.0f;
        float pctAutoef = ((float)(exp->res.nivelAutoeficacia[i] - LIKERT_MIN) /
                           (float)(LIKERT_MAX - LIKERT_MIN)) * 100.0f;

        if (exp->res.usoNarrativaEnCalculo) {
            float ratioLex = (float)exp->res.coincidenciasLexicas[i] / MAX_COINCIDENCIAS_LEXICAS;
            float pctLex;
            if (ratioLex > 1.0f) {
                ratioLex = 1.0f;
            }
            pctLex = ratioLex * 100.0f;
            exp->res.afinidadAreas[i] = (PESO_INTERES_CON_NARRATIVA * pctInteres) +
                                        (PESO_AUTOEFICACIA_CON_NARRATIVA * pctAutoef) +
                                        (PESO_NARRATIVA_LEXICA * pctLex);
        } else {
            exp->res.afinidadAreas[i] = (PESO_INTERES_SIN_NARRATIVA * pctInteres) +
                                        (PESO_AUTOEFICACIA_SIN_NARRATIVA * pctAutoef);
        }
    }

    ordenarAreasPorAfinidad(exp->res.afinidadAreas, exp->res.rankingAreas);
}

static void imprimirDesgloseArea(FILE *out, const ExpedienteVocacional *exp, int idx, int puesto) {
    int n1 = exp->res.nivelInteres[idx];
    int n2 = exp->res.nivelAutoeficacia[idx];
    float pctI = ((float)(n1 - LIKERT_MIN) / (float)(LIKERT_MAX - LIKERT_MIN)) * 100.0f;
    float pctE = ((float)(n2 - LIKERT_MIN) / (float)(LIKERT_MAX - LIKERT_MIN)) * 100.0f;

    fprintf(out, "PUESTO #%d: %s\n", puesto, NOMBRES_AREAS[idx]);
    fprintf(out, "  - Afinidad total: %.1f%% (escala 0%% a 100%%)\n", exp->res.afinidadAreas[idx]);

    if (exp->res.usoNarrativaEnCalculo) {
        float ratioLex = (float)exp->res.coincidenciasLexicas[idx] / MAX_COINCIDENCIAS_LEXICAS;
        if (ratioLex > 1.0f) ratioLex = 1.0f;
        fprintf(out, "  - Desglose: Interes %d/5 (%.0f%% x 40%%) + Autoeficacia %d/5 (%.0f%% x 40%%) + Narrativa (%d raices -> %.0f%% x 20%%)\n",
                n1, pctI, n2, pctE, exp->res.coincidenciasLexicas[idx], ratioLex * 100.0f);
        if (exp->res.coincidenciasLexicas[idx] > 0) {
            fprintf(out, "  - Raices detectadas en tu narrativa: [%s]\n",
                    exp->res.raicesEncontradas[idx]);
        } else {
            fprintf(out, "  - Raices detectadas en tu narrativa: Ninguna coincidencia literal.\n");
        }
    } else {
        fprintf(out, "  - Desglose: Interes %d/5 (%.0f%% x 50%%) + Autoeficacia %d/5 (%.0f%% x 50%%) [Sin narrativa aun]\n",
                n1, pctI, n2, pctE);
    }

    /* Explicacion generada dinamicamente a partir de los puntajes reales */
    if (n1 >= 4 && n2 >= 4) {
        fprintf(out, "  - Lectura de perfil: Alta coincidencia entre gusto teorico y confianza practica.\n");
    } else if (n1 >= 4 && n2 <= 2) {
        fprintf(out, "  - Lectura de perfil: Alto interes, pero baja confianza practica (conviene explorar talleres basicos).\n");
    } else if (n1 <= 2 && n2 >= 4) {
        fprintf(out, "  - Lectura de perfil: Te sientes capaz en el area, pero manifiestas bajo interes personal.\n");
    } else if (n1 <= 2 && n2 <= 2) {
        fprintf(out, "  - Lectura de perfil: Afinidad baja tanto en interes como en autoeficacia percibida.\n");
    } else {
        fprintf(out, "  - Lectura de perfil: Afinidad intermedia; amerita mayor contraste con planes de estudio.\n");
    }

    fprintf(out, "  - Programas de referencia: %s.\n", CARRERAS_SUGERIDAS[idx]);
    fprintf(out, "  - Competencias clave: %s.\n\n", COMPETENCIAS_AREAS[idx]);
}

void mostrarRecomendacionTransparente(const ExpedienteVocacional *exp) {
    int i;

    printf("\n======================================================================\n");
    printf("   MOTOR DE RECOMENDACION TRANSPARENTE (PUNTAJE PONDERADO)            \n");
    printf("======================================================================\n");
    if (exp->res.usoNarrativaEnCalculo) {
        printf("Formula activa: 40%% Interes + 40%% Autoeficacia + 20%% Coincidencias lexicas.\n");
        printf("Limitacion: La busqueda lexica usa coincidencias literales (strstr) y\n");
        printf("no interpreta negaciones (ej. 'no me gusta programar') ni sinonimos.\n\n");
    } else {
        printf("Formula activa: 50%% Interes + 50%% Autoeficacia (entrevista narrativa pendiente).\n\n");
    }

    for (i = 0; i < 3; i++) {
        imprimirDesgloseArea(stdout, exp, exp->res.rankingAreas[i], i + 1);
    }

    printf("--- CONTRASTE Y AUTONOMIA DECISIONAL ---\n");
    if (exp->res.entrevistaCompletada) {
        printf("Opciones declaradas en tu narrativa: 1) %s | 2) %s | 3) %s\n",
               exp->narrativa.carrerasExploradas[0],
               exp->narrativa.carrerasExploradas[1],
               exp->narrativa.carrerasExploradas[2]);
    } else {
        printf("Opciones declaradas en narrativa: Pendiente (ejecuta la Opcion 2).\n");
    }

    if (exp->res.caasCompletado && exp->res.ansiedadCompletada) {
        printf("Indicadores de soporte: Adaptabilidad = %.2f/5.00 | Ansiedad = %.2f/5.00 | Semaforo = [%s]\n",
               exp->res.promedioCAAS, exp->res.promedioAnsiedad, exp->res.semaforo);
    } else {
        printf("Indicadores de adaptabilidad/ansiedad: Pendientes (ejecuta la Opcion 3).\n");
    }
    printf("Principio etico: Estos puntajes son orientativos; la decision final es del estudiante.\n");
}

/* ============================================================================
 * MODULO 4: VIABILIDAD SOCIOECONOMICA Y GRATUIDAD (LEY 2307 DE 2023)
 * ============================================================================ */

int capturarDatosSocioeconomicos(ExpedienteVocacional *exp) {
    printf("\n======================================================================\n");
    printf("   VIABILIDAD SOCIOECONOMICA Y RUTAS DE ACCESO (COLOMBIA)             \n");
    printf("======================================================================\n");

    if (!leerEnteroRango("Estrato socioeconomico (0=Sin estrato/Rural, 1 a 6): ",
                         0, 6, &exp->socio.estrato)) return 0;
    if (!leerGrupoSisben("Grupo Sisben IV (A, B, C, D o N si no sabe/no tiene): ",
                         &exp->socio.sisbenGrupo)) return 0;

    printf("Pertenencia etnica o poblacion priorizada (opcional):\n");
    printf("  1. Ninguno / Prefiere no indicar\n");
    printf("  2. Poblacion Indigena\n");
    printf("  3. Comunidad Negra, Afrocolombiana, Raizal o Palenquera (NARP)\n");
    printf("  4. Poblacion Rrom\n");
    printf("  5. Victima del conflicto armado (RUV)\n");
    if (!leerEnteroRango("Seleccione una opcion (1-5): ",
                         1, 5, &exp->socio.grupoPoblacional)) return 0;

    printf("Tipo de Institucion de Educacion Superior (IES) que planea considerar:\n");
    printf("  1. IES Publica (ej. Universidad del Cauca, SENA, universidades publicas)\n");
    printf("  2. IES Privada\n");
    printf("  3. Aun no decide\n");
    if (!leerEnteroRango("Seleccione una opcion (1-3): ",
                         1, 3, &exp->socio.tipoIES)) return 0;

    if (!leerFloatRango("Promedio academico general (escala colombiana 1.0 a 5.0): ",
                        PROMEDIO_MIN, PROMEDIO_MAX, &exp->socio.promedioEscala5)) return 0;

    if (!leerEnteroRango("Conectividad a internet en el hogar (1=Baja/Rural, 2=Media, 3=Alta): ",
                         1, 3, &exp->socio.conectividad)) return 0;

    exp->res.socioeconomicoCompletado = 1;
    return 1;
}

static void escribirViabilidadEnFlujo(FILE *out, const ExpedienteVocacional *exp) {
    int cumpleCriterioGratuidad = 0;

    if (exp->socio.estrato <= 3 ||
        exp->socio.sisbenGrupo == 'A' ||
        exp->socio.sisbenGrupo == 'B' ||
        exp->socio.sisbenGrupo == 'C' ||
        exp->socio.grupoPoblacional >= 2) {
        cumpleCriterioGratuidad = 1;
    }

    fprintf(out, "\n======================================================================\n");
    fprintf(out, "   ORIENTACION SOCIOECONOMICA Y POLITICA DE GRATUIDAD                 \n");
    fprintf(out, "   Referencia: Ley 2307 de 2023 y Decreto 2271 de 2023 (Colombia)     \n");
    fprintf(out, "======================================================================\n");

    if (exp->res.aptitudesCompletadas) {
        fprintf(out, "Area priorizada en evaluacion: %s (%.1f%%)\n",
                NOMBRES_AREAS[exp->res.rankingAreas[0]],
                exp->res.afinidadAreas[exp->res.rankingAreas[0]]);
    } else {
        fprintf(out, "Area priorizada en evaluacion: Pendiente (ejecuta la Opcion 4).\n");
    }

    fprintf(out, "Perfil ingresado: Estrato %d | Sisben IV: %c | Grupo: %s | Promedio: %.2f/5.00\n\n",
            exp->socio.estrato, exp->socio.sisbenGrupo,
            etiquetaGrupoPoblacional(exp->socio.grupoPoblacional),
            exp->socio.promedioEscala5);

    /* Analisis de gratuidad acorde a Ley 2307 de 2023 */
    if (cumpleCriterioGratuidad) {
        if (exp->socio.tipoIES == 1 || exp->socio.tipoIES == 3) {
            fprintf(out, "* Politica de Gratuidad (IES Publicas): Cumples criterios de focalizacion\n");
            fprintf(out, "  de la Ley 2307 de 2023 (estratos 1, 2, 3 o sin estrato; Sisben A/B/C;\n");
            fprintf(out, "  o poblacion indigena, NARP, Rrom o victima) para matricula gratuita\n");
            fprintf(out, "  en programas de pregrado de IES PUBLICAS (ej. Universidad del Cauca).\n");
        } else {
            fprintf(out, "* Politica de Gratuidad: Aunque cumples criterios socioeconomicos de la\n");
            fprintf(out, "  Ley 2307 de 2023, ten en cuenta que esta aplica UNICAMENTE en IES\n");
            fprintf(out, "  PUBLICAS. Para IES privadas revisa becas propias y fondos condonables.\n");
        }
    } else {
        fprintf(out, "* Financiacion: Con estrato %d y sin focalizacion priorizada en Sisben A-C,\n",
                exp->socio.estrato);
        fprintf(out, "  se sugiere consultar becas al merito academico, descuentos institucionales\n");
        fprintf(out, "  o lineas de credito educativo.\n");
    }

    if (exp->socio.grupoPoblacional == 2) {
        fprintf(out, "* Fondos diferenciales: Explora el Fondo Alvaro Ulcue Chocue (ICETEX)\n");
        fprintf(out, "  y cupos especiales para comunidades indigenas en universidades publicas.\n");
    } else if (exp->socio.grupoPoblacional == 3) {
        fprintf(out, "* Fondos diferenciales: Explora el Fondo de Comunidades Negras (ICETEX)\n");
        fprintf(out, "  y programas de bienestar diferencial.\n");
    } else if (exp->socio.grupoPoblacional == 5) {
        fprintf(out, "* Fondos diferenciales: Explora el Fondo de Reparacion para el Acceso,\n");
        fprintf(out, "  Permanencia y Graduacion de Poblacion Victima (MEN / ICETEX).\n");
    }

    /* Orientacion academica (criterios internos orientativos, no normativos) */
    if (exp->socio.promedioEscala5 >= UMBRAL_PROMEDIO_MERITO) {
        fprintf(out, "* Desempeno academico (%.2f/5.00): Promedio competitivo para monitorias,\n",
                exp->socio.promedioEscala5);
        fprintf(out, "  semilleros de investigacion y becas institucionales al merito.\n");
    } else if (exp->socio.promedioEscala5 < UMBRAL_PROMEDIO_REFUERZO) {
        fprintf(out, "* Desempeno academico (%.2f/5.00): Se sugiere refuerzo preuniversitario\n",
                exp->socio.promedioEscala5);
        fprintf(out, "  en lectura critica y razonamiento cuantitativo para fortalecer admision.\n");
    } else {
        fprintf(out, "* Desempeno academico (%.2f/5.00): Base solida; prepara pruebas de admision\n",
                exp->socio.promedioEscala5);
        fprintf(out, "  y revisa los puntajes de corte historicos del programa de interes.\n");
    }

    /* Conectividad y modalidad */
    if (exp->socio.conectividad == 1) {
        fprintf(out, "* Accesibilidad digital: Conectividad baja/rural. Prioriza modalidad\n");
        fprintf(out, "  presencial con acceso a bibliotecas y salas de computo institucionales.\n");
    } else {
        fprintf(out, "* Accesibilidad digital: Conectividad adecuada para modalidad presencial,\n");
        fprintf(out, "  hibrida o uso complementario de cursos abiertos en linea (MOOCs).\n");
    }

    fprintf(out, "\n[Aviso Normativo]: Esta orientacion resume lineamientos generales de la\n");
    fprintf(out, "Ley 2307 de 2023 y debe verificarse directamente con la oficina de\n");
    fprintf(out, "admisiones o bienestar universitario de cada institucion.\n");
}

void mostrarAnalisisViabilidad(const ExpedienteVocacional *exp) {
    escribirViabilidadEnFlujo(stdout, exp);
}

/* ============================================================================
 * MODULO 5: REPORTE INTEGRAL Y PERSISTENCIA REAL (.TXT Y .CSV)
 * ============================================================================ */

void escribirReporteEnFlujo(FILE *out, const ExpedienteVocacional *exp) {
    int i;

    fprintf(out, "\n======================================================================\n");
    fprintf(out, "         EXPEDIENTE VOCACIONAL INTEGRAL - PROYECTO DE VIDA            \n");
    fprintf(out, "======================================================================\n\n");

    fprintf(out, "------- 1. DATOS GENERALES Y CONSENTIMIENTO -------\n");
    fprintf(out, "Estudiante   : %s | Edad: %d anos | Grado/Semestre: %d\n",
            exp->datos.nombreEstudiante, exp->datos.edad, exp->datos.semestre);
    fprintf(out, "Institucion  : %s\n", exp->datos.institucionEducativa);
    fprintf(out, "Fecha        : %s | Orientador: %s | Modalidad: %c\n",
            exp->datos.fechaAplicacion, exp->datos.orientador, exp->datos.modalidad);
    fprintf(out, "Acudiente    : %s | Guardado autorizado: %s\n",
            exp->consent.nombreAcudiente,
            exp->consent.autorizaGuardarArchivos ? "Si" : "No");

    fprintf(out, "\n------- 2. EXPLORACION NARRATIVA (LIFE DESIGN) -------\n");
    if (exp->res.entrevistaCompletada) {
        for (i = 0; i < MAX_OPCIONES; i++) {
            fprintf(out, "Modelo %d: %s | Motivo: %s\n",
                    i + 1, exp->narrativa.admiro[i], exp->narrativa.admirar[i]);
        }
        fprintf(out, "Parecido deseado: %s | Diferencia actual: %s\n",
                exp->narrativa.parecer, exp->narrativa.diferencia);
        for (i = 0; i < MAX_OPCIONES; i++) {
            fprintf(out, "Canal/Programa %d: %s\n", i + 1, exp->narrativa.canales[i]);
        }
        fprintf(out, "Favorito: %s (Atrae: %s | Evita: %s)\n",
                exp->narrativa.favorito, exp->narrativa.tema, exp->narrativa.contenidoEvitado);
        fprintf(out, "Proyecto de canal propio: %s\n", exp->narrativa.canalPropio);
        fprintf(out, "Historia favorita: %s | Trama: %s\n",
                exp->narrativa.historia, exp->narrativa.trama);
        fprintf(out, "Protagonista: %s | Conexion vital: %s\n",
                exp->narrativa.personaje, exp->narrativa.conexionVida);
        fprintf(out, "Lema: \"%s\" (Origen: %s | Significado: %s | Uso: %s)\n",
                exp->narrativa.lema, exp->narrativa.origenLema,
                exp->narrativa.significadoLema, exp->narrativa.momentoLema);
        for (i = 0; i < MAX_OPCIONES; i++) {
            fprintf(out, "Recuerdo %d (\"%s\"): %s [Emocion: %s]\n",
                    i + 1, exp->narrativa.tituloRecuerdo[i],
                    exp->narrativa.recuerdo[i], exp->narrativa.sentir[i]);
        }
        for (i = 0; i < MAX_OPCIONES; i++) {
            fprintf(out, "Materia fav %d: %s (%s) | Menos afin %d: %s (%s)\n",
                    i + 1, exp->narrativa.materiaFav[i], exp->narrativa.motivoFav[i],
                    i + 1, exp->narrativa.materiaMenos[i], exp->narrativa.motivoMenos[i]);
        }
        fprintf(out, "Tiempo libre: %s | Talento reconocido: %s\n",
                exp->narrativa.actividadesLibres, exp->narrativa.talentoDistinto);
    } else {
        fprintf(out, "[Pendiente]: Entrevista narrativa no realizada en esta sesion.\n");
    }

    fprintf(out, "\n------- 3. INDICADORES SOCIOEMOCIONALES Y SEMAFORO -------\n");
    if (exp->res.caasCompletado) {
        fprintf(out, "Adaptabilidad (breve, inspirada en CAAS): %.2f / 5.00 [P=%d, C=%d, Cu=%d, Cf=%d]\n",
                exp->res.promedioCAAS, exp->res.puntajesCAAS[0], exp->res.puntajesCAAS[1],
                exp->res.puntajesCAAS[2], exp->res.puntajesCAAS[3]);
    } else {
        fprintf(out, "Adaptabilidad: [Pendiente]\n");
    }

    if (exp->res.ansiedadCompletada) {
        fprintf(out, "Ansiedad vocacional percibida           : %.2f / 5.00\n",
                exp->res.promedioAnsiedad);
        fprintf(out, "Familiaridad con herramientas de IA     : %d / 5\n",
                exp->res.familiaridadIA);
    } else {
        fprintf(out, "Ansiedad vocacional percibida           : [Pendiente]\n");
    }
    fprintf(out, "Semaforo de acompanamiento              : [%s]\n", exp->res.semaforo);

    fprintf(out, "\n------- 4. RECOMENDACION TRANSPARENTE POR AREAS (TOP 3) -------\n");
    if (exp->res.aptitudesCompletadas) {
        for (i = 0; i < 3; i++) {
            imprimirDesgloseArea(out, exp, exp->res.rankingAreas[i], i + 1);
        }
    } else {
        fprintf(out, "[Pendiente]: Evaluacion de interes y autoeficacia no realizada.\n");
    }

    if (exp->res.socioeconomicoCompletado) {
        escribirViabilidadEnFlujo(out, exp);
    } else {
        fprintf(out, "\n------- 5. VIABILIDAD SOCIOECONOMICA -------\n");
        fprintf(out, "[Pendiente]: Modulo socioeconomico no realizado.\n");
    }

    fprintf(out, "\n------- 6. AUTORIA IDENTITARIA Y PLAN LONGITUDINAL (8 SEMANAS) -------\n");
    if (exp->res.entrevistaCompletada) {
        fprintf(out, "Frase identitaria: \"Yo soy alguien que %s\"\n", exp->narrativa.yoSoy);
        fprintf(out, "Reto vital       : %s\n", exp->narrativa.retoResolver);
        fprintf(out, "Carreras declaradas: 1) %s | 2) %s | 3) %s\n\n",
                exp->narrativa.carrerasExploradas[0],
                exp->narrativa.carrerasExploradas[1],
                exp->narrativa.carrerasExploradas[2]);
    }

    fprintf(out, "Plan de Seguimiento (8 semanas):\n");
    fprintf(out, "  - Semanas 1 y 2 (Exploracion): %s\n",
            exp->res.entrevistaCompletada ? exp->narrativa.accionDosSemanas
                                          : "Definir una accion concreta de exploracion.");
    fprintf(out, "  - Semanas 3 y 4 (Contraste): Entrevistar a un estudiante o egresado de %s.\n",
            exp->res.entrevistaCompletada ? exp->narrativa.carrerasExploradas[0]
                                          : "tu carrera de mayor interes");
    fprintf(out, "  - Semanas 5 y 6 (Inmersion): Revisar malla curricular y taller practico de %s.\n",
            exp->res.aptitudesCompletadas ? NOMBRES_AREAS[exp->res.rankingAreas[0]]
                                          : "tu area academica prioritaria");
    fprintf(out, "  - Semanas 7 y 8 (Reevaluacion): Repetir la sesion y comparar con %s.\n",
            ARCHIVO_HISTORIAL_CSV);

    fprintf(out, "\n------- 7. LIMITACIONES Y PRINCIPIO ETICO -------\n");
    fprintf(out, "- Los resultados son orientativos y NO reemplazan psicoorientacion profesional.\n");
    fprintf(out, "- Las escalas son indicadores breves exploratorios (no baremos clinicos).\n");
    fprintf(out, "- El analisis lexico busca raices literales y no interpreta negaciones.\n");
    fprintf(out, "- Este proyecto de vida refleja la voz y autonomia del estudiante.\n");
    fprintf(out, "======================================================================\n\n");
}

int exportarExpedienteTXT(const ExpedienteVocacional *exp) {
    FILE *f = fopen(ARCHIVO_EXPEDIENTE_TXT, "w");
    if (f == NULL) {
        printf("[Error]: No se pudo crear el archivo %s.\n", ARCHIVO_EXPEDIENTE_TXT);
        return 0;
    }

    escribirReporteEnFlujo(f, exp);
    fclose(f);
    printf("[OK]: Expediente completo guardado en '%s'.\n", ARCHIVO_EXPEDIENTE_TXT);
    return 1;
}

int registrarEnHistorialCSV(const ExpedienteVocacional *exp) {
    FILE *check;
    FILE *f;
    int escribirEncabezado = 0;
    char fechaLimpia[30];
    char nombreLimpio[100];
    char instLimpia[150];
    char areaLimpia[100];

    check = fopen(ARCHIVO_HISTORIAL_CSV, "r");
    if (check == NULL) {
        escribirEncabezado = 1;
    } else {
        if (fgetc(check) == EOF) {
            escribirEncabezado = 1;
        }
        fclose(check);
    }

    f = fopen(ARCHIVO_HISTORIAL_CSV, "a");
    if (f == NULL) {
        printf("[Error]: No se pudo abrir '%s' para guardar el historial.\n",
               ARCHIVO_HISTORIAL_CSV);
        return 0;
    }

    if (escribirEncabezado) {
        fprintf(f, "Fecha,Estudiante,Edad,GradoSemestre,Institucion,Adaptabilidad,Ansiedad,Semaforo,AreaTop1,AfinidadTop1,Estrato,Sisben\n");
    }

    limpiarParaCSV(exp->datos.fechaAplicacion, fechaLimpia, sizeof(fechaLimpia));
    limpiarParaCSV(exp->datos.nombreEstudiante, nombreLimpio, sizeof(nombreLimpio));
    limpiarParaCSV(exp->datos.institucionEducativa, instLimpia, sizeof(instLimpia));
    if (exp->res.aptitudesCompletadas) {
        limpiarParaCSV(NOMBRES_AREAS[exp->res.rankingAreas[0]], areaLimpia, sizeof(areaLimpia));
    } else {
        strcpy(areaLimpia, "Pendiente");
    }

    fprintf(f, "%s,%s,%d,%d,%s,%.2f,%.2f,%s,%s,%.1f,%d,%c\n",
            fechaLimpia,
            nombreLimpio,
            exp->datos.edad,
            exp->datos.semestre,
            instLimpia,
            exp->res.caasCompletado ? exp->res.promedioCAAS : 0.0f,
            exp->res.ansiedadCompletada ? exp->res.promedioAnsiedad : 0.0f,
            exp->res.semaforo,
            areaLimpia,
            exp->res.aptitudesCompletadas ? exp->res.afinidadAreas[exp->res.rankingAreas[0]] : 0.0f,
            exp->res.socioeconomicoCompletado ? exp->socio.estrato : -1,
            exp->res.socioeconomicoCompletado ? exp->socio.sisbenGrupo : 'N');

    fclose(f);
    printf("[OK]: Registro agregado al historial '%s'.\n", ARCHIVO_HISTORIAL_CSV);
    return 1;
}

void consultarHistorialCSV(void) {
    FILE *f;
    char linea[512];
    int filas = 0;

    f = fopen(ARCHIVO_HISTORIAL_CSV, "r");
    if (f == NULL) {
        printf("\n[Info]: Aun no existe el archivo '%s'.\n", ARCHIVO_HISTORIAL_CSV);
        printf("Completa una sesion con guardado autorizado (Opcion 1 o 6) para crearlo.\n");
        return;
    }

    printf("\n======================================================================\n");
    printf("   HISTORIAL DE SESIONES REGISTRADAS (%s)                             \n",
           ARCHIVO_HISTORIAL_CSV);
    printf("======================================================================\n");

    while (fgets(linea, sizeof(linea), f) != NULL) {
        size_t len = strcspn(linea, "\r\n");
        linea[len] = '\0';
        if (filas == 0) {
            printf("Columnas: %s\n", linea);
            printf("----------------------------------------------------------------------\n");
        } else {
            printf("[%d] %s\n", filas, linea);
        }
        filas++;
    }

    fclose(f);

    if (filas <= 1) {
        printf("(El archivo no contiene sesiones registradas aun.)\n");
    } else {
        printf("----------------------------------------------------------------------\n");
        printf("Total de sesiones registradas: %d\n", filas - 1);
    }
}
