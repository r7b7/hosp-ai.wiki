# Simple Java Application with Hosp-Ai

1. Add maven dependency

     `<dependency>
	<groupId>com.github.r7b7</groupId>
	<artifactId>hosp-ai</artifactId>
	<version>v1.0.0-alpha.1</version>
      </dependency>`

     `<repository>
			<id>jitpack.io</id>
			<url>https://jitpack.io</url>
		</repository>`

2. Add prompt in Main class

      `public static void main( String[] args )
      {

        //Set Assistant Message (Optional) - If not set, library sets an auto message
        Message assistantMsg = new Message(Role.assistant,"You are an helpful assistant");

        //Declare additional params (Optional) - If not set, remains empty
        Map<Param,Object> params = Map.of(
            Param.temperature, 0.7,
            Param.max_token, 1000
        );
     
        //Create Service Instance - Create for the provider of your choice

        LLMService service = LLMServiceFactory.createService(Provider.OPENAI, "<OPENAI-KEY>", "gpt-4");
       
        LLMService service = LLMServiceFactory.createService(Provider.ANTHROPIC, "<ANTHROPIC-KEY>", "claude-3-5-sonnet-20241022");
         
        LLMService service = LLMServiceFactory.createService(Provider.OLLAMA, "gemma2");

        LLMService service = LLMServiceFactory.createService(Provider.GROQ, "<GROQ-KEY>", "mixtral-8x7b-32768");


        //Set PromptEngine with additional params OR simply pass the service instance - comment out one of the promptEngine instances
        PromptEngine promptEngine = new PromptEngine(service, assistantMsg, params);

        PromptEngine promptEngine = new PromptEngine(service); 


        // Synchronous usage
        CompletionResponse response = promptEngine.getResponse("<input_query>");
        System.out.println("Response in Main: " + response);

        // Asynchronous usage
        promptEngine.getResponseAsync("<input_query>")
              .thenAccept(asyncResponse -> System.out.println("Async Response: " + asyncResponse))
              .join(); 
    }`

3. Build and Run

# Spring Boot application with Hosp-Ai
TBA