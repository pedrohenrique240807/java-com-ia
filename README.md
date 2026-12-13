Aqui está tudo em uma única mensagem e um único bloco. As linhas `=== caminho ===` só separam os arquivos e não fazem parte do código.

```
=== pom.xml ===
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.4.5</version>
    <relativePath/>
  </parent>

  <groupId>com.exemplo</groupId>
  <artifactId>orcamento</artifactId>
  <version>1.0.0</version>
  <name>orcamento</name>

  <properties>
    <java.version>21</java.version>
    <spring-ai.version>1.0.0</spring-ai.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-bom</artifactId>
        <version>${spring-ai.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-starter-model-openai</artifactId>
    </dependency>
    <dependency>
      <groupId>com.h2database</groupId>
      <artifactId>h2</artifactId>
      <scope>runtime</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>


=== src/main/resources/application.properties ===
spring.application.name=orcamento

spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o-mini
spring.ai.openai.audio.transcription.options.model=whisper-1
spring.ai.openai.audio.transcription.options.language=pt
spring.ai.openai.audio.speech.options.model=tts-1
spring.ai.openai.audio.speech.options.voice=alloy
spring.ai.openai.audio.speech.options.response-format=mp3

spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB

spring.datasource.url=jdbc:h2:mem:orcamento
spring.jpa.hibernate.ddl-auto=update


=== src/main/java/com/exemplo/orcamento/OrcamentoApplication.java ===
package com.exemplo.orcamento;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrcamentoApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrcamentoApplication.class, args);
    }
}


=== src/main/java/com/exemplo/orcamento/domain/TipoTransacao.java ===
package com.exemplo.orcamento.domain;

public enum TipoTransacao {
    RECEITA,
    DESPESA
}


=== src/main/java/com/exemplo/orcamento/domain/Transacao.java ===
package com.exemplo.orcamento.domain;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
public class Transacao {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String descricao;

    private BigDecimal valor;

    private String categoria;

    @Enumerated(EnumType.STRING)
    private TipoTransacao tipo;

    private LocalDate data = LocalDate.now();

    protected Transacao() {
    }

    public Transacao(String descricao, BigDecimal valor, String categoria, TipoTransacao tipo) {
        this.descricao = descricao;
        this.valor = valor;
        this.categoria = categoria;
        this.tipo = tipo;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getDescricao() {
        return descricao;
    }

    public void setDescricao(String descricao) {
        this.descricao = descricao;
    }

    public BigDecimal getValor() {
        return valor;
    }

    public void setValor(BigDecimal valor) {
        this.valor = valor;
    }

    public String getCategoria() {
        return categoria;
    }

    public void setCategoria(String categoria) {
        this.categoria = categoria;
    }

    public TipoTransacao getTipo() {
        return tipo;
    }

    public void setTipo(TipoTransacao tipo) {
        this.tipo = tipo;
    }

    public LocalDate getData() {
        return data;
    }

    public void setData(LocalDate data) {
        this.data = data;
    }
}


=== src/main/java/com/exemplo/orcamento/repository/TransacaoRepository.java ===
package com.exemplo.orcamento.repository;

import com.exemplo.orcamento.domain.TipoTransacao;
import com.exemplo.orcamento.domain.Transacao;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.math.BigDecimal;
import java.time.LocalDate;

public interface TransacaoRepository extends JpaRepository<Transacao, Long> {

    @Query("""
            select coalesce(sum(t.valor), 0) from Transacao t
            where t.tipo = :tipo and t.data between :ini and :fim
            """)
    BigDecimal somarPorTipo(@Param("tipo") TipoTransacao tipo,
                            @Param("ini") LocalDate ini,
                            @Param("fim") LocalDate fim);

    @Query("""
            select coalesce(sum(t.valor), 0) from Transacao t
            where lower(t.categoria) = lower(:cat)
              and t.tipo = com.exemplo.orcamento.domain.TipoTransacao.DESPESA
              and t.data between :ini and :fim
            """)
    BigDecimal somarPorCategoria(@Param("cat") String cat,
                                 @Param("ini") LocalDate ini,
                                 @Param("fim") LocalDate fim);
}


=== src/main/java/com/exemplo/orcamento/tools/FinanceiroTools.java ===
package com.exemplo.orcamento.tools;

import com.exemplo.orcamento.domain.TipoTransacao;
import com.exemplo.orcamento.domain.Transacao;
import com.exemplo.orcamento.repository.TransacaoRepository;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDate;

@Component
public class FinanceiroTools {

    private final TransacaoRepository repo;

    public FinanceiroTools(TransacaoRepository repo) {
        this.repo = repo;
    }

    @Tool(description = "Registra uma despesa no orçamento do usuário")
    public String registrarDespesa(
            @ToolParam(description = "Descrição curta, ex: almoço") String descricao,
            @ToolParam(description = "Valor em reais") BigDecimal valor,
            @ToolParam(description = "Categoria, ex: alimentação, transporte, lazer") String categoria) {
        if (valor == null || valor.signum() <= 0) {
            return "Valor inválido. Informe um valor maior que zero.";
        }
        repo.save(new Transacao(descricao, valor, categoria, TipoTransacao.DESPESA));
        return "Despesa registrada: %s - R$ %s (%s)".formatted(descricao, valor, categoria);
    }

    @Tool(description = "Registra uma receita (entrada de dinheiro)")
    public String registrarReceita(
            @ToolParam(description = "Descrição, ex: salário") String descricao,
            @ToolParam(description = "Valor em reais") BigDecimal valor) {
        if (valor == null || valor.signum() <= 0) {
            return "Valor inválido. Informe um valor maior que zero.";
        }
        repo.save(new Transacao(descricao, valor, "receita", TipoTransacao.RECEITA));
        return "Receita registrada: %s - R$ %s".formatted(descricao, valor);
    }

    @Tool(description = "Consulta o total gasto em uma categoria no mês atual")
    public BigDecimal gastoNaCategoria(
            @ToolParam(description = "Nome da categoria") String categoria) {
        LocalDate hoje = LocalDate.now();
        return repo.somarPorCategoria(categoria, hoje.withDayOfMonth(1), hoje);
    }

    @Tool(description = "Retorna o saldo do mês atual (receitas menos despesas)")
    public BigDecimal saldoDoMes() {
        LocalDate hoje = LocalDate.now();
        LocalDate ini = hoje.withDayOfMonth(1);
        return repo.somarPorTipo(TipoTransacao.RECEITA, ini, hoje)
                .subtract(repo.somarPorTipo(TipoTransacao.DESPESA, ini, hoje));
    }
}


=== src/main/java/com/exemplo/orcamento/config/ChatClientConfig.java ===
package com.exemplo.orcamento.config;

import com.exemplo.orcamento.tools.FinanceiroTools;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ChatClientConfig {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder, FinanceiroTools tools) {
        return builder
                .defaultSystem("""
                        Você é um assistente de orçamento financeiro pessoal.
                        Responda sempre em português do Brasil, de forma curta e natural,
                        pois sua resposta será lida em voz alta.
                        Use as ferramentas disponíveis para registrar ou consultar dados.
                        Nunca invente valores: se faltar informação, pergunte.
                        """)
                .defaultTools(tools)
                .build();
    }
}


=== src/main/java/com/exemplo/orcamento/service/AssistenteService.java ===
package com.exemplo.orcamento.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class AssistenteService {

    private final ChatClient chatClient;

    public AssistenteService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String responder(String comando) {
        return chatClient.prompt().user(comando).call().content();
    }
}


=== src/main/java/com/exemplo/orcamento/service/VozService.java ===
package com.exemplo.orcamento.service;

import org.springframework.ai.audio.transcription.AudioTranscriptionPrompt;
import org.springframework.ai.openai.OpenAiAudioSpeechModel;
import org.springframework.ai.openai.OpenAiAudioTranscriptionModel;
import org.springframework.core.io.ByteArrayResource;
import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;

@Service
public class VozService {

    private final OpenAiAudioTranscriptionModel transcricao;
    private final OpenAiAudioSpeechModel fala;

    public VozService(OpenAiAudioTranscriptionModel transcricao, OpenAiAudioSpeechModel fala) {
        this.transcricao = transcricao;
        this.fala = fala;
    }

    public String transcrever(MultipartFile arquivo) throws IOException {
        String nome = arquivo.getOriginalFilename() != null ? arquivo.getOriginalFilename() : "audio.mp3";
        var resource = new ByteArrayResource(arquivo.getBytes()) {
            @Override
            public String getFilename() {
                return nome;
            }
        };
        return transcricao.call(new AudioTranscriptionPrompt(resource)).getResult().getOutput();
    }

    public byte[] sintetizar(String texto) {
        return fala.call(texto);
    }
}


=== src/main/java/com/exemplo/orcamento/controller/VozController.java ===
package com.exemplo.orcamento.controller;

import com.exemplo.orcamento.service.AssistenteService;
import com.exemplo.orcamento.service.VozService;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestPart;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.Map;

@RestController
@RequestMapping("/api")
public class VozController {

    private final VozService voz;
    private final AssistenteService assistente;

    public VozController(VozService voz, AssistenteService assistente) {
        this.voz = voz;
        this.assistente = assistente;
    }

    @PostMapping(value = "/voz",
            consumes = MediaType.MULTIPART_FORM_DATA_VALUE,
            produces = "audio/mpeg")
    public ResponseEntity<byte[]> comandoDeVoz(@RequestPart("audio") MultipartFile audio) throws IOException {
        String comando = voz.transcrever(audio);
        String resposta = assistente.responder(comando);
        byte[] mp3 = voz.sintetizar(resposta);

        return ResponseEntity.ok()
                .header("X-Transcricao", URLEncoder.encode(comando, StandardCharsets.UTF_8))
                .contentType(MediaType.parseMediaType("audio/mpeg"))
                .body(mp3);
    }

    @PostMapping("/texto")
    public Map<String, String> comandoDeTexto(@RequestBody Map<String, String> body) {
        return Map.of("resposta", assistente.responder(body.get("comando")));
    }
}
```

Para rodar: defina `OPENAI_API_KEY` e execute `mvn spring-boot:run`. Teste com:

```bash
curl -X POST localhost:8080/api/texto -H "Content-Type: application/json" -d '{"comando":"Gastei 45 reais com almoço hoje"}'
curl -X POST localhost:8080/api/voz -F "audio=@comando.mp3" --output resposta.mp3
```
