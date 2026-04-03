# 🧠 Taller Final - Fundamentos Algorítmicos

## 📌 Autor

### Nombre: [Yeison Rojo]
### Curso: Fundamentos Algorítmicos

---

# 🔷 SECCIÓN A: Fundamentos Lógicos

## ✅ 1. Evaluación de Motor Aritmético

### 📌 Expresión

```
resultado <- 5 + 3 * 2 ^ 2 - (10 MOD 3)
```

### 📊 Desarrollo paso a paso

* 2^2 = 4
* 3 * 4 = 12
* 10 MOD 3 = 1
* 5 + 12 - 1 = **16**

### 💻 Código

```pseint
Algoritmo MotorAritmetico
	
    Definir resultado Como Entero
    Definir paso1, paso2, paso3 Como Entero
	
    // Paso 1: Potencia
    paso1 <- 2 ^ 2        // 4
	
    // Paso 2: Multiplicación
    paso2 <- 3 * paso1    // 3 * 4 = 12
	
    // Paso 3: Módulo
    paso3 <- 10 MOD 3     // 1
	
    // Paso 4: Operación final
    resultado <- 5 + paso2 - paso3   // 5 + 12 - 1 = 16
	
    Escribir "Resultado final: ", resultado
	
FinAlgoritmo
```

### 🖥 Evidencia

![Demostracion 1](./imgs/Motor_Aritmetico.PNG)

---

## ✅ 2. Álgebra Booleana Operacional

### 📌 Datos

* var_A = Verdadero
* var_B = Falso
* var_C = Verdadero

### 📊 Evaluación

* var_A O var_B = Verdadero
* No(Verdadero) = Falso
* No(var_B) = Verdadero
* var_C Y Verdadero = Verdadero
* Falso Y Verdadero = **Falso**

### 💻 Código

```pseint
Algoritmo AlgebraBooleana
	
    Definir var_A, var_B, var_C Como Logico
    Definir resultado_logico Como Logico
    Definir paso1, paso2, paso3 Como Logico
	
    var_A <- Verdadero
    var_B <- Falso
    var_C <- Verdadero
	
    // Paso 1: (var_A O var_B)
    paso1 <- var_A O var_B          // Verdadero
	
    // Paso 2: No(paso1)
    paso2 <- No paso1              // Falso
	
    // Paso 3: No(var_B)
    paso3 <- No var_B              // Verdadero
	
    // Paso 4: (var_C Y paso3)
    paso3 <- var_C Y paso3         // Verdadero
	
    // Paso 5: Resultado final
    resultado_logico <- paso2 Y paso3   // Falso
	
    Escribir "Resultado lógico: ", resultado_logico
	
FinAlgoritmo
```

### 🖥 Evidencia

![Demostracion 2](./imgs/Algebra_Booleana.PNG)

---

## ✅ 3. Depuración de Software (Debugging)

### ❌ Problemas detectados

* Uso incorrecto de operador lógico (O en lugar de Y)
* Variables no declaradas
* Falta de FinSi

### 💻 Código corregido

```pseint
Algoritmo SelectorCandidatos
	
    // Definición de variables
    Definir estatura_ingresada Como Real
    Definir peso_ingresado Como Real
	
    // Entrada de datos
    Escribir "Ingrese estatura (m):"
    Leer estatura_ingresada
	
    Escribir "Ingrese peso (kg):"
    Leer peso_ingresado
	
    // Evaluación del perfil (condición estricta)
    Si estatura_ingresada > 1.70 Y peso_ingresado < 80 Entonces
        Escribir "Validación del perfil: Correcta."
    Sino
        Escribir "Validación del perfil: Fallida."
    FinSi
	
FinAlgoritmo
```

### 🖥 Evidencia

![Demostracion 3](./imgs/Selector_Candidatos.PNG)

---

# 🔷 SECCIÓN B: Sistema de Nómina

## 💻 Código

```pseint
Algoritmo NominaTechSolutionsCore
	
    // =========================
    // DEFINICIÓN DE VARIABLES
    // =========================
    Definir nombre_operador Como Cadena
    Definir horas_ejecutadas Como Real
    Definir tarifa_hora Como Real
    Definir horas_extra Como Real
    Definir subtotal_bruto Como Real
    Definir total_descuentos Como Real
    Definir salario_neto Como Real
	
    // =========================
    // INICIALIZACIÓN
    // =========================
    tarifa_hora <- 35000
	
    // =========================
    // ENTRADA DE DATOS
    // =========================
    Escribir "=== SISTEMA DE NOMINA TechSolutions Core ==="
    Escribir "Ingrese nombre del operador:"
    Leer nombre_operador
	
    Escribir "Ingrese horas trabajadas en el mes:"
    Leer horas_ejecutadas
	
    // =========================
    // CÁLCULO DE SALARIO BRUTO
    // =========================
    Si horas_ejecutadas <= 160 Entonces
        subtotal_bruto <- horas_ejecutadas * tarifa_hora
    Sino
        horas_extra <- horas_ejecutadas - 160
        subtotal_bruto <- (160 * tarifa_hora) + (horas_extra * tarifa_hora * 1.35)
    FinSi
	
    // =========================
    // CÁLCULO DE DEDUCCIONES
    // =========================
    Si subtotal_bruto < 1500000 Entonces
        total_descuentos <- subtotal_bruto * 0.04
    Sino
        Si subtotal_bruto < 3000000 Entonces
            total_descuentos <- (subtotal_bruto * 0.06) + (subtotal_bruto * 0.02)
        Sino
            total_descuentos <- (subtotal_bruto * 0.08) + (subtotal_bruto * 0.04) + (subtotal_bruto * 0.01)
        FinSi
    FinSi
	
    // =========================
    // SALARIO NETO
    // =========================
    salario_neto <- subtotal_bruto - total_descuentos
	
    // =========================
    // SALIDA - DESPRENDIBLE CLI
    // =========================
    Escribir " "
    Escribir "========== DESPRENDIBLE DE PAGO =========="
    Escribir "Operador: ", nombre_operador
    Escribir "Horas trabajadas: ", horas_ejecutadas
    Escribir "------------------------------------------"
    Escribir "Subtotal Salario Bruto: $", subtotal_bruto
    Escribir "Total Retenciones: $", total_descuentos
    Escribir "------------------------------------------"
    Escribir "SALARIO NETO VALIDADO: $", salario_neto
    Escribir "=========================================="
	
FinAlgoritmo
```

### 🖥 Evidencia

![Demostracion 4](./imgs/Nomina_1.PNG)
![Demostracion 4](./imgs/Nomina_2.PNG)
![Demostracion 4](./imgs/Nomina_3.PNG)

---

# 🔷 SECCIÓN C: Cajero Cripto

## 💻 Código

```pseint
Algoritmo CajeroCripto
	
    // =========================
    // DEFINICIÓN DE VARIABLES
    // =========================
    Definir saldo_disponible Como Real
    Definir opcion Como Entero
    Definir retiro Como Real
    Definir inversion Como Real
    Definir btc_comprado Como Real
    Definir continuar Como Logico
	
    // =========================
    // INICIALIZACIÓN
    // =========================
    saldo_disponible <- 5000.0
    continuar <- Verdadero
	
    // =========================
    // BUCLE PRINCIPAL (MENÚ)
    // =========================
    Mientras continuar = Verdadero Hacer
		
        Escribir " "
        Escribir "=== TERMINAL DE CONEXIÓN CRIPTO ==="
        Escribir "[1] Consultar estado de cuenta corriente"
        Escribir "[2] Retiro estricto de fondos USD"
        Escribir "[3] Ejecutar Orden de Compra de Bitcoin (BTC)"
        Escribir "[4] Finalizar sesión"
        Escribir "Seleccione una opción:"
        Leer opcion
		
        Segun opcion Hacer
			
				// =========================
				// CASE 1: CONSULTAR SALDO
				// =========================
            1:
                Escribir "Saldo disponible actual: $", saldo_disponible, " USD"
				
				// =========================
				// CASE 2: RETIRO
				// =========================
            2:
                Escribir "Ingrese monto a retirar:"
                Leer retiro
				
                Si retiro > saldo_disponible Entonces
                    Escribir "EXCEPCIÓN: Flujo de fondos insuficientes en la bóveda actual"
                Sino
                    saldo_disponible <- saldo_disponible - retiro
                    Escribir "Transacción exitosa. Nuevo saldo: $", saldo_disponible
                FinSi
				
				// =========================
				// CASE 3: COMPRA BTC
				// =========================
            3:
                Escribir "Ingrese monto en USD a invertir en BTC:"
                Leer inversion
				
                Si inversion > saldo_disponible Entonces
                    Escribir "EXCEPCIÓN: Flujo de fondos insuficientes en la bóveda actual"
                Sino
                    btc_comprado <- inversion / 60000
                    saldo_disponible <- saldo_disponible - inversion
                    Escribir "Compra ejecutada correctamente."
                    Escribir "BTC adquirido: ", btc_comprado
                    Escribir "Saldo restante: $", saldo_disponible
                FinSi
				
				// =========================
				// CASE 4: SALIR
				// =========================
            4:
                Escribir "Cerrando sesión..."
                continuar <- Falso
				
				// =========================
				// CASO POR DEFECTO
				// =========================
            De Otro Modo:
                Escribir "ERROR: Protocolo Inexistente"
				
        FinSegun
		
    FinMientras
	
FinAlgoritmo

```

### 🖥 Evidencia

![Demostracion 5](./imgs/Cajero_1.PNG)
![Demostracion 5](./imgs/Cajero_2.PNG)
![Demostracion 5](./imgs/Cajero_3.PNG)

---