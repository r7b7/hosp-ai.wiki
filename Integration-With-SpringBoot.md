HOSP-AI works seamlessly with SpringBoot. It's up to the developer to decide whether they want to use the default client implementation that's included in the library or want to customize it further using features supported explicitly by Spring Boot framework.

1. Add Maven Dependency

    ```
     <repositories>
      <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
      </repository>
     </repositories>

    <dependency>
     <groupId>com.github.r7b7</groupId>
     <artifactId>hosp-ai</artifactId>
     <version>v1.0.0-alpha.2</version>
    </dependency> 

2. If using a custom client, write a client class and extend either one of the interfaces provided by the library (IGroqClient, IAnthropicClient, IOllamaClient, IOpenAIClient).

 Next, override the method

     CompletionResponse generateCompletion(CompletionRequest request)

and provide your implementation.

3. Once client class is written, set the customized client in LLMClientFactory class. Service class gets client instance from this factory class.
     ```
      private CustomGroqClient customGroqClient;
      LLMClientFactory.setGroqClient(customGroqClient);

4. Done, now we can add APIs and invoke LLMs

     ```
      @GetMapping("/prompt")
      public CompletionResponse getChatCompletion(@RequestParam String query) {
        var response = greetingsService.getChatCompletion(query);
        return response;
      }

## Sample Service Class

     ```
     @Service
     public class GreetingsService {

     private CustomGroqClient customGroqClient;

     public CompletionResponse getChatCompletion(String query) {
        LLMClientFactory.setGroqClient(customGroqClient);
        ILLMService service = LLMServiceFactory.createService(Provider.GROQ, "<GROK_API_KEY>", "mixtral-8x7b-32768");
        PromptEngine promptEngine = new PromptEngine(service);
        CompletionResponse response = promptEngine.sendQuery(query);
        return response;
     }

     public GreetingsService(CustomGroqClient customGroqClient) {
        this.customGroqClient = customGroqClient;
     }

     }

## Sample Client Class

   public class CustomGroqClient implements IGroqClient {
    private final RestTemplate restTemplate;

    public CustomGroqClient(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    @Override
    public CompletionResponse generateCompletion(CompletionRequest request) {
        CompletionResponse response = null;
        try {
            System.out.println("Inside Custom Groq Client");
            ObjectMapper objectMapper = new ObjectMapper();
            String jsonRequest;

            jsonRequest = objectMapper.writeValueAsString(request.requestBody());

            response = sendPostRequest(request.apiKey(), jsonRequest);
        } catch (JsonProcessingException e) {
            System.out.println(e);
        }
        return response;
    }

    public CompletionResponse sendPostRequest(String apiKey, String reqBody) {
        String url = "https://api.groq.com/openai/v1/chat/completions"; 

        // Set headers if needed
        HttpHeaders headers = new HttpHeaders();
        headers.set("Content-Type", "application/json");
        headers.set("Authorization", "Bearer " + apiKey);

        // Wrap the request body and headers in HttpEntity
        HttpEntity<Object> request = new HttpEntity<>(reqBody, headers);

        // Make the POST request
        ResponseEntity<String> response = restTemplate.exchange(
                url,
                HttpMethod.POST,
                request,
                String.class);

        return extractResponseText(response.getBody()); 
    }

    private CompletionResponse extractResponseText(String responseBody) {
        List<Message> msgs = null;
        OpenAIResponse response = null;
        ErrorResponse error = null;

        try {
            ObjectMapper mapper = new ObjectMapper();
            response = mapper.readValue(responseBody, OpenAIResponse.class);
            msgs = response.choices().stream()
                    .map(choice -> new Message(choice.message().role(), choice.message().content())).toList();
        } catch (Exception ex) {
            error = new ErrorResponse("Exception occurred in extracting response", ex);
        }
        return new CompletionResponse(msgs, null, error);
    }

## Download Code

To download the complete code - check this [repo](https://github.com/rubykv/code-examples/tree/master/hosp-ai-demo) 