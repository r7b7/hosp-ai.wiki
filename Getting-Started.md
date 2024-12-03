# Simple Java Application 

1. Add jitpack and hosp-ai maven dependency
   ```bash
      <dependency>
       <groupId>com.github.r7b7</groupId>
       <artifactId>hosp-ai</artifactId>
       <version>v1.0.0-alpha.1</version>
      </dependency>

      <repository>
       <id>jitpack.io</id>
       <url>https://jitpack.io</url>
      </repository>

2. Invoke chat completion API from a provider of your liking - We use Grok here
   ```bash
      public static void main( String[] args )
      {
        //Create Service Instance 
        LLMService service = LLMServiceFactory.createService(Provider.GROQ, "<GROQ-KEY>", "mixtral-8x7b-32768");

        //Set Service instance in PromptEngine 
        PromptEngine promptEngine = new PromptEngine(service); 

        // Synchronous usage
        CompletionResponse response = promptEngine.getResponse("Tell me a Goat Joke");
        System.out.println("Response in Main: " + response);
      }
     
# Send Additional Params to LLM

1. Add jitpack and hosp-ai maven dependency
   ```bash
      <dependency>
       <groupId>com.github.r7b7</groupId>
       <artifactId>hosp-ai</artifactId>
       <version>v1.0.0-alpha.1</version>
      </dependency>

      <repository>
       <id>jitpack.io</id>
       <url>https://jitpack.io</url>
      </repository>

2. Invoke chat completion API by passing additional params
   ```bash
      public static void main( String[] args )
      {

        //Set Assistant Message 
        Message assistantMsg = new Message(Role.assistant,"You are an helpful assistant");

        //Declare additional params 
        Map<Param,Object> params = Map.of(
            Param.temperature, 0.7,
            Param.max_token, 1000
        );
     
        //Create Service Instance - Create for the provider of your choice

        LLMService service = LLMServiceFactory.createService(Provider.OPENAI, "<OPENAI-KEY>", "gpt-4");

        //Set PromptEngine 
        PromptEngine promptEngine = new PromptEngine(service, assistantMsg, params);

        // Synchronous usage
        CompletionResponse response = promptEngine.getResponse("<input_query>");
        System.out.println("Response in Main: " + response);
    }

# Asynchronous Response from LLM

1. Follow any of the above examples
2. Update synchronous call to promptEngine with an Asynchronous call
   ```bash
      promptEngine.getResponseAsync("<input_query>")
              .thenAccept(asyncResponse -> System.out.println("Async Response: " + asyncResponse))
              .join(); 