import java.util.Scanner;

public class ProgramaTriage{
    //  Declarar el Scanner "sc" como variable global
    public static Scanner sc = new Scanner(System.in);

    public static double PAM(int pSistolica, int pDiastolica){
        return (pSistolica+(2*pDiastolica))/3.0;  
    }

    public static String clasificarTriage(int pSistolica, int pDiastolica, int Edad, double Temperatura, int Frecuenciacardiaca){
        if ((pSistolica <90) || (pDiastolica <60) || (Temperatura >= 39.0) || (Frecuenciacardiaca >=130)){
            return "ROJO";
        }
        if ((Edad >=65) ||(Temperatura >=38.0 && Temperatura <=39.0) || (Frecuenciacardiaca >=110 && Frecuenciacardiaca <=129) ){
            return "AMARILLO";
        } else {
            return "VERDE";
        }
    }

    public static void main(String[] args){
        /**
         *  Declarar las variables para que el usuario ingrese los siguientes datos:
         *      1. Número del paciente (int)
         *      2. Nombre del paciente (String)
         *      3. Edad del paciente (int)
         *      4. Temperatura del paciente (double)
         *      5. Frecuencia cardiaca (int)
         *      6. Presión sistólica (int)
         *      7. Presión diastólica (int)
         */
        int numeroPaciente, edadPaciente, frecuencia, pSistolica, pDiastolica;
        int rojo=0, amarillo=0, verde=0;
        double temperatura;
        String nombre;
        
        System.out.println("\n===== PROGRMA DE CLASIFICACION =====");
        System.out.println("INGRESA EL NUMERO DE PACIENTES A INGRESA:");

        System.out.print("Numero de pacientes: ");
        numeroPaciente = sc.nextInt();
        sc.nextLine();

        //  Inicio del ciclo for
        for(int i=0; i<numeroPaciente; i++){
            System.out.print("\nNombre del Paciente: ");
            nombre = sc.nextLine().trim();

            System.out.print("\nEdad del Paciente: ");
            edadPaciente = sc.nextInt();

            System.out.print("\nTemperatura del Paciente: ");
            temperatura = sc.nextDouble();

            System.out.print("\nFrecuencia cardiaca del Paciente: ");
            frecuencia = sc.nextInt();

            System.out.print("\nPresion sistolica del Paciente: ");
            pSistolica = sc.nextInt();

            System.out.print("\nPresion diastolica del Paciente: ");
            pDiastolica = sc.nextInt();

            double pam = PAM(pSistolica, pDiastolica);
            System.out.println("PAM del paciente: "+pam);

            System.out.println();
            String clasificacion = clasificarTriage(pSistolica, pDiastolica, edadPaciente, temperatura, frecuencia);
            if (clasificacion.equals("ROJO")) {
                rojo++;
            }
            if (clasificacion.equals("AMARILLO")) {
                amarillo++;
            }
            if (clasificacion.equals("VERDE")) {
                verde++;
            }
        }

        //  Mostrar resultados al usuario
        System.out.println("\n===== CLASIFICACION DE TRIAGE ======");
        System.out.println("TOTAL DE CASOS ROJOS: "+ rojo);
        System.out.println("TOTAL DE CASOS AMARILLOS: "+ amarillo);
        System.out.println("TOTAL DE CASOS VERDES: "+ verde);                             

        /*   Prueba de código
        System.out.println("NUMERO DE PACIENTES: "+numeroPaciente);
        System.out.println("NOMBRE: "+nombre);
        System.out.println("EDAD: "+edadPaciente);
        System.out.println("TEMPERATURA: "+temperatura+"°C");
        System.out.println("FRECUENCIA CARDIACA: "+frecuencia);
        System.out.println("PRESION SISTOLICA: "+pSistolica);
        System.out.println("PRESION DIASTOLICA: "+pDiastolica);

        double PAM = PAM(pSistolica,pDiastolica);
        System.out.println(PAM);

        String color = clasificarTriage(pSistolica, pDiastolica, edadPaciente, temperatura, frecuencia);
        System.out.println(color);*/
    }
}
