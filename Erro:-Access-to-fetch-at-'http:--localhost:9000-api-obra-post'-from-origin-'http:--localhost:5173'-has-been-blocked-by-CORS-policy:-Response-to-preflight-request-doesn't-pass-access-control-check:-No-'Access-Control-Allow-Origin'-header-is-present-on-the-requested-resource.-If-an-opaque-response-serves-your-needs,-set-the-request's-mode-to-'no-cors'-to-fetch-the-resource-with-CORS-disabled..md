Para resolver este erro é simples, basta seguir estes passos.

-Certifique-se que o http esta correto.
-Adicione no seu controller que voce esta chamando a annotation "@CrossOrigin("*")"
Exemplo:

@Controller
@RequestMapping(value = "/api/obra")
@CrossOrigin("*")
public class ObraController {
}

O que essa annotation faz é deixar com que a api receba requisições de todas as origens.