Some time we will publish a "bridge" on maven. Until that, unfortunately, you'll have to set up Spring Boot yourself. Here's something that will hopefully work for you. This should of course be reworked later to allow proper configuration et.c. but in the meanwhile this is something that will allow you to try out Twig with spring boot. Place the templates under "src/main/resources/templates" and name them "*.twig".

`<your namespace>/web/servlet/view/twig/TwigView.java`:
```java
package <your namespace>.web.servlet.view.twig;

import org.springframework.web.servlet.view.AbstractTemplateView;
import org.twig.Environment;
import org.twig.loader.FilesystemLoader;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.util.Map;

public class TwigView extends AbstractTemplateView {
    @Override
    protected void renderMergedTemplateModel(Map<String, Object> model, HttpServletRequest request, HttpServletResponse response) throws Exception {
        FilesystemLoader loader = new FilesystemLoader(); 
        loader.addPath(getClass().getClassLoader().getResource("templates").toString());

        Environment environment = new Environment(loader);

        environment
                .enableDebug()
                .enableStrictTypes()
                .enableStrictVariables();

        response.getWriter().write(environment.render(getUrl(), model));
    }
}
```

`<your namespace>/web/servlet/view/twig/TwigViewResolver.java`:
```java
package <your namespace>.web.servlet.view.twig;

import org.springframework.web.servlet.view.AbstractTemplateViewResolver;

public class TwigViewResolver extends AbstractTemplateViewResolver {
    public TwigViewResolver() {
        setViewClass(TwigView.class);
    }

    public TwigViewResolver(String prefix, String suffix) {
        this();
        setPrefix(prefix);
        setSuffix(suffix);
    }
}
```

`<your namespace>/config/MvcConfig.java`:
```java
package <your namespace>.config;

import com.smokingtracker.web.servlet.view.twig.TwigViewResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.ViewResolver;
import org.springframework.web.servlet.config.annotation.DefaultServletHandlerConfigurer;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;

@Configuration
public class MvcConfig extends WebMvcConfigurerAdapter {
    @Bean
    public ViewResolver getViewResolver() {
        ViewResolver resolver = new TwigViewResolver("", ".html.twig");

        return resolver;
    }

    @Override
    public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
        configurer.enable();
    }
}

```