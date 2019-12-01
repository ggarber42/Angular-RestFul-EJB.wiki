O objetivo dessa wiki é como montar um app em **Angular**, então a parte sobre o **EJB** não será um guia. Mas sim uma apresentação do código com o qual o app irá ser **integrado**.

### IDE

Nesse projeto foi utilizada a **IDE ECLIPSE**

### ÁRVORE DE PROJETOS

![Imagem da árvore de projetos](https://github.com/ggarber42/Angular-RestFul-EJB/blob/master/images/2019-12-01_15h07_07.png)

### Service.java

```java
package edu.misha.ws;

import java.util.List;
import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.criteria.CriteriaBuilder;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Root;
import javax.ws.rs.Consumes;
import javax.ws.rs.FormParam;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;
import javax.ws.rs.core.Context;
import javax.ws.rs.core.MediaType;


import edu.misha.model.Client;

/**
 * Session Bean implementation class Service
 */
@Path("/v1")
@Stateless
public class Service {

    /**
     * Default constructor. 
     */
    public Service() {
        // TODO Auto-generated constructor stub
    }
    
    @PersistenceContext(unitName = "Crud")
	private EntityManager em;
    
	@GET
	@Path("/hello")
	public String  hello() {
		//http://localhost:8080/Crud/ws/v1/hello
		return "hello";
	}
	
	@POST
	@Consumes("application/x-www-form-urlencoded")
	@Path("/create")
	@Produces(MediaType.APPLICATION_JSON)
	public Client create(@FormParam("name") String name, @FormParam("email") String email) {
		Client client = new Client();
		client.setName(name);
		client.setEmail(email);
		em.persist(client);
		return client;
	}
	
	@GET
	@Path("/read")
	@Produces(MediaType.APPLICATION_JSON)
	public List<Client>  read() {
		//https://docs.jboss.org/hibernate/entitymanager/3.6/reference/en/htm
		//http://localhost:8080/Crud/ws/v1/read
		CriteriaBuilder builder = em.getCriteriaBuilder();
		CriteriaQuery<Client> criteria = builder.createQuery(Client.class );
		Root<Client> client = criteria.from( Client.class );
		criteria.select(client);
		return em.createQuery(criteria).getResultList();
	}
	
	@GET
	@Path("/delete/{id}")
	@Produces(MediaType.APPLICATION_JSON)
	public String delete(@PathParam("id") long id) {
		Client client = em.find(Client.class, id);
		em.remove(client);
		StringBuilder json = new StringBuilder();
		json.append("{\"result\":\"true\", \"id\":\"" + id + "\"}");
		return json.toString();
	}
	
	@POST
	@Consumes("application/x-www-form-urlencoded")
	@Path("/update")
	@Produces(MediaType.APPLICATION_JSON)
	public Client update(@FormParam("id") long id, @FormParam("name") String name, @FormParam("email") String email) {
		Client client = em.find(Client.class, id);
		client.setName(name);
		client.setEmail(email);
		return em.merge(client);
	}

}
```
### Configuration.java

```java

package edu.misha.ws;

import java.util.Set;

import javax.ws.rs.ApplicationPath;
import javax.ws.rs.core.Application;

@ApplicationPath(value="/ws")
public class Configuration extends Application {
	
	@Override
	public Set<Class<?>> getClasses() {
		Set<Class<?>> resources = new java.util.HashSet<Class<?>>();
		addRestResourceClasses(resources);
		return resources;
	}

	private void addRestResourceClasses(Set<Class<?>> resources) {
		resources.add(edu.misha.ws.Service.class);
	}

}
```

[HOME](https://github.com/ggarber42/Angular-RestFul-EJB/wiki)