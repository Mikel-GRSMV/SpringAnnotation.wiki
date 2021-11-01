Теперь будем конфигурировать без context.xml - файла.

-создам класс AppConfig. Повешу на него @Configuration
AppConfig - конфигурационный класс Spring'а, замена context.xml-файла.
    @Bean
    public Message message(){
        return new HelloMessage(" Mike");
    }
    @Bean
    public MessageRendererInterface rendererInterface(){
        return new MessageRendererError(message());
    }
создали два bean'а и связали их.
- в классе IndependentMessageRenderer, я оставляю:
    @Autowired
    private MessageRendererInterface rendererInterface;
и навешиваю @Component

-в Main работаю на уровне классов:
 ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
 IndependentMessageRenderer renderer = context.getBean(IndependentMessageRenderer.class);
 renderer.print();

 JavaConfig - позволяет нам применять IoC/DI, но избавиться от context.xml-файла.
 -интерфейс Message предоставляет текст
 -интерфейс MessageRendererInterface печатает сообщение
 -у Message есть две реализации/компонента - Bye & Hello
 -у MessageRendererInterface две реализации/компонента
 И я хочу чтобы все 4 компонента были независимы друг от друга, я это и сделал. В явном виде ни один компонент не принимает
 другой компонент.

 -Самым непонятным моментом является IndependentMessageRenderer!!
@Autowired - нажимаем переходим к MessageRendererInterface, те этот bean заинжектит  в MessageRendererInterface.
@Component - я для MessageRendererInterface bean сделал, для Message bean сделал. А для IndependentMessageRenderer я bean
не делал, хотя он в Main доступен как bean. ТЕ эта аннотация говорит Spring'у, что объект этого класса является bean'ом.
ТЕ мы не явно метод пишем bean а написали @Component(Spring сам создаст его объект и сам его свяжет).
-Я в принципе мог везде повесить @Component и Spring сам все свяжет и все будет рабоать, но я сделал так для примера.
@Bean применяется только к методам которые создают bean'ы.Она применяется когда класс написан не нами и мы не можем повесить
на него аннотацию @Component.
@Component - если класс наш, то спокойно вешаем аннотацию и радуемся.Spring сам его подцепит, он использует ComponentScan("")
и просто просканируем все пакеты на наличие этих bean'ов и создаст bean.