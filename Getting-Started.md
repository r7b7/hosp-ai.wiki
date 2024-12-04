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

2. Invoke chat completion API from a provider of your liking - We use OpenAI here
   ```bash
      public static void main( String[] args )
      {
        //Create Service Instance 
        ILLMService service = LLMServiceFactory.createService(Provider.OPENAI, "<OPENAI-API-KEY>", "gpt-4");

        //Set Service instance in PromptEngine 
        PromptEngine promptEngine = new PromptEngine(service); 

        // Synchronous usage
        CompletionResponse response = promptEngine.getResponse("what's the stock symbol of JOBY Aviation?");
        System.out.println("Response in Main: " + response);
      }

  Response

        CompletionResponse[messages=[Message[role=assistant, content=The stock symbol for JOBY Aviation is "JOBY".]], 
        metaData={provider=OpenAi, completion_tokens=12, total_tokens=39, id=chatcmpl-Aapjib0oXcXRcB6vJPi7GyzNar1s7, 
        prompt_tokens=27, model=gpt-4-0613}, error=null]
     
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
        String systemMessage = "Give output in consistent format";

       //Set params
        Map<String,Object> params = Map.of(
            "max_completion_tokens", 50
        );
     
        //Create Service Instance - Create for the provider of your choice

        LLMService service = LLMServiceFactory.createService(Provider.OPENAI, "<OPENAI-KEY>", "gpt-4");

        //Set PromptEngine 
        PromptEngine promptEngine = new PromptEngine(service, params, systemMessage);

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

# Few shot prompts
Few-shot prompting is a technique where a language model is given a small number of examples (few-shots) within the prompt to guide its response. It helps the model understand the task by showcasing the input-output pattern, improving its accuracy without fine-tuning.

1. Import maven dependencies as shown above

2. We can make use of setting a system role here.

We can optionally set values for params like max_tokens or temperature but it's not needed as such for few-shot prompts. If not set, params can be set as null.

Next, we can set a list of messages and corresponding role as examples;

        LLMService service = LLMServiceFactory.createService(Provider.OPENAI, "<OPENAI-KEY>", "gpt-4");

        // Set system message
        // Use Common System Message Templates or create your own String and pass it to PromptEngine instance.

        //Set params - Optional
        Map<String,Object> params = Map.of(
            "max_completion_tokens", 50
        );

        //Create an instance of promptEngine
        PromptEngine promptEngine = new PromptEngine(service, params, MessageTemplate.consistentOutputMessageTemplate);

        //Set examples of type Message
        List<Message> messages = List.of(new Message(Role.user, "what's the stock symbol of ARCHER Aviation?"),
        new Message(Role.assistant, "{\"company\":\"Archer\", \"symbol\":\"ACHR\"}"),
        new Message(Role.user, "what's the stock symbok of JOBY Aviation?"));

        CompletionResponse response = promptEngine.getResponse(messages);
        System.out.println("Response in Main: " + response);

Response:
         
        CompletionResponse[messages=[Message[role=assistant, content={"company":"Palantir Technology", "symbol":"PLTR"}]], metaData= 
        {prompt_tokens=57, model=gpt-4-0613, provider=OpenAi, completion_tokens=14, total_tokens=71, id=chatcmpl- 
        Aar5qiUffzCXoK2ultBgMmd4qoSCI}, error=null]