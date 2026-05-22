# sistema-integral-de-gesti-n-de-clientes-servicios-y-reserv
main.py
cliente.py
servicio.py
reserva.py
excepciones.py
logger.py
logs.txt
class Errorsistema(exception):
pass
class ClienteinvalidoError(ErrorSistema):
pass
class ServicioNoDisponibleError(ErrorSistema):
pass
class ReservaError(Errorsistema):
pass
from datetime import datetime
def registrar_log(mensaje):
whit open("logs.txt","a")as archivo:
archivo.write(f"{datetime.now()}-{mensaje}/n")
class cliente:
def__init__(self,nombre,email):
if not nombre:
raise clienteinvalidadoError("Nombre vacio")
if"@"not in email:
raise clienteinvalidoError("email invalido")

self.__nombre=nombre
self.__email=email

def get_nombre(self):
return self.__nombre

def get_email(self):
return self.__email
from abc import ABC,abstractmethod
class Servicio(ABC)

@abstractmethod
def calcular_costo(self):
pass
@abstractmethod
def descripcion(self):
pass
class ReservaSala(servicio):
def__init__(self,horas):
def calcular_costo(self):
return self.horas*50000
def descripcion(self):
return f"reserva de sala por {self.horas}horas"
class alquilerEquipo(servicio):
def__init__(self,dias):
self.dias=dias
def calcular_costo(self):
return self.dias*30000
def descripcion(self):
return f"alquiler de equipo por {self.dias}dias"
class Asesoria(servicio):
def__init__(self,horas):
self.horas=horas
def calcular_costo(self):
return self.horas*80000
def descripcion(self):
return f"asesoria por {self.horas}horas"
class reservaSala(servicio):

def calcular_costo(self,impuesto=0,descuento=0):
costo=self.horas*50000
costo +=costo*impuesto
costo-=costo*descuento
return costo
class reserva:
def__init__(self, cliente, servicio):
self.cliente=cliente
self.servicio=servicio
self.estado="pendiente"
def confirmar(self):
    try:
        self.estado="confirmada"
        excep excepcion as e:
        registrar_log(str(e)
        raise ReservaError("error al confirmar la reserva")from e
        def cancelar(self):
            self.estado="cancelada"
            def procesar(self):
                try:
                    costo=self.srvicio.calcular_costo()
                    except excepcion as e:
                        registrar_log(str(e))
                        raise reservaError("error al procesar")from e
                        else:
                            return costo
                            finally:
                                print("proceso finalizado"))
                                from logger import registrar_log

def main():
    reservas = []

    # 1. Cliente válido
    try:
        c1 = Cliente("Maria", "maria@email.com")
    except Exception as e:
        registrar_log(e)

    # 2. Cliente inválido
    try:
        c2 = Cliente("", "correo")
    except Exception as e:
        registrar_log(e)

    # 3. Servicio válido
    s1 = ReservaSala(2)

    # 4. Reserva válida
    try:
        r1 = Reserva(c1, s1)
        print(r1.procesar())
        r1.confirmar()
        reservas.append(r1)
    except Exception as e:
        registrar_log(e)

    # 5. Error en servicio
    try:
        s2 = AlquilerEquipo(-5)
    except Exception as e:
        registrar_log(e)

    # agrega más casos hasta completar 10

if __name__ == "__main__":
    main()
