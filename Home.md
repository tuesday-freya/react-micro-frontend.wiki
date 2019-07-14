### How it works
The templating system manages loading all components / micro-apps based on template configurations defined at the site level. The site configuration contains information on how and where all plug-in components will be rendered based on route taken by the user.

<i>example: configurations/site/redbox.js</i>
```js
{
  name: 'redbox',
    templates: [
        {
            alias: 'search',
            productLine: 'movies',
            plugin: {
                path: 'components/layout-one/layout-one.template'
            },
            zones: [
                {
                    alias: 'movie-list',
                    plugin: {
                        name: 'MovieSearchApp',
                        path: '/micro-apps/redbox/search/static/js/redbox-search-micro-app.js',
                        isMicroApp: true,
                        props: {

                        }
                    },
                },
                {
                    alias: 'movie-details',
                    plugin: {
                        name: 'MovieDetailsApp',
                        path: '/micro-apps/redbox/details/static/js/redbox-details-micro-app.js',
                        isMicroApp: true,
                        props: {

                        }
                    },
                }
            ]
        }
    ]
}
```
<b>Template Definitions</b><br/>
These values are used to locate configurations based on route and the zones defined within a templates layout.

* <i>Alias</i> - The alias uniquely identifies the placeholder that will contain the injected component/micro app.
* <i>Product Line</i> - Identifies the product line the configuration was created for.
* <i>Zones</i> - Additional nested configurations that specify components/micro apps that are defined for various placeholders within a template.

<b>Plugin Definitions</b><br/>
These values define which component or micro app that will be rendered for the route and zone.

* <i>Name</i> - The name of the micro-app that will be injected (not used for components).
* <i>Path</i> - The path to the component or micro-app that will be rendered.
* <i>IsMicroApp</i> - Flag used to identify if the plugin is a component or micro-app.
* <i>Props</i> - Props are additional settings that control features of a given component / micro-app.

### What are templates

Templates are nothing more than components that have predefined zones (placeholders) for dynamically injecting content. The example below represents a template with two zones whose content is managed by the site configuration. Each zone is identified with a name (movie-details, movie-list) which is referenced by the configuration to specify the plug-in that will be rendered.

![alt text](https://github.com/eschall/react-micro-frontend/blob/master/documentation/images/template-example.png) 

The snippet below is an example of the render method for the layout template used by the POC. The template contains two zones that can accept injected content that are identified by the `<TemplateLoaderComponent />`. This component expects to have the name of the zone passed in as a prop, which allows it to reference the correct template configuration while injecting the content.

```jsx
return (

      <div>
        <div class='layout-one'>

          <div class='layout-one-header'>
            
            <div class='layout-one-header-body' style={{backgroundImage: `url(${'/images/redbox.jpeg'}`}}>

            <div class='movie-search-container'>
              <input class='movie-search-field' value={searchTerm} placeholder='Search movie title...' onChange={this.onSearchTermChange}/>  
            </div>

            </div>

          </div>

          <div class='movie-container'>

            <div class='movie-details-zone'>              
              <TemplateLoaderComponent {...this.props} zone='movie-details' selectedVideo={selectedVideo}/>
            </div>

            <div class='movie-list-zone'>              
              <TemplateLoaderComponent {...this.props} zone='movie-list' search={searchTerm} onSelectionChange={this.onSelectionChange}/>
            </div>

          </div>
        </div>
      </div>
    );
  }
```
### Routes

In this POC, all routes are managed by a single dynamic route. The route provides values for site, productline and page which are all used by the templating system to identify which components will be rendered.

```jsx
<Switch>
    <Route exact path="/:site/:productLine/:page/" component={SuspendedComponent()} />
    <Redirect from="*" to="/redbox/movies/search/" />
</Switch>

...

function SuspendedComponent() {
  return props => (
    <Suspense fallback={<div>Loading...</div>}>
      <SiteContainer {...props} />
    </Suspense>
  );
}
```

### Breaking it down
There are four main components that pull everything together. The diagram below illustrates the flow starting with loading the requested route and dynamically injecting the configured components at runtime.

![alt text](https://raw.githubusercontent.com/eschall/react-plugin-templates/master/documentation/images/template-loader-flow.png)

#### Site Container

The site container component is used in the POC to simulate an async request that retrieves the site configuration. Its sole responsibility is to load the site configuration from a file based on the route and store it in redux. This would potentially be replaced with an API call in the future to retrieve the configuration from the backend.

```jsx
class SiteContainer extends Component{

    render() {

        // Reference the route params.
        const { match: { params } } = this.props;

        // Retrieve the name of the site from the route, default if not found.
        var siteName = params.site === undefined ? 'default' : params.site;

        this.loadSiteConfig(siteName);
    
        return  <TemplateLoaderComponent {...this.props} />
    }

    loadSiteConfig(siteName) {

        // Lookup the site configuration in redux.
        var site = store.getState().siteTemplates;

        // Verify we found the site configuration.
        if(site === undefined || site.name !== siteName) {
    
            // The site has not been loaded yet, import the configuration.
            const promise = import(`../../configurations/site/${siteName}.js`).then(
                result => 
                { 
                    // Store the site configuration in redux.
                    store.dispatch(loadSite(result.config));
                }
            );

            throw promise;
        }
    }
 }

```

#### Template Loader

The template loader handles retrieveing the template configuration from redux based on the specified route and optionally zone. Once the template has been identified, the loader passes the configuration into a zone component and returns it.

```jsx
class TemplateLoaderComponent extends Component{

    render() {

        // Reference the route params.
        const { match: { params }, zone } = this.props;

        // Retrieve the name of the product line from the route, default if not found.
        var productLineName = params.productLine === undefined ? 'default' : params.productLine;

        // Retrieve the name of the page from the route, default if not found. 
        var templateName = params.page === undefined ? 'default' : params.page;

        // Lookup the template configuration in redux.
        var templateConfig = this.templateConfig(templateName, productLineName, zone);

        return <Zone {...this.props} config={templateConfig} />
    }

    templateConfig(pageType, productLineName, zone) {

        // Attempt the retrieve the templates configuration by product line and page name.
        var config = this.props.siteTemplates.templates.find(page => { return page.productLine === productLineName && page.type === pageType });

        if (config === undefined) {

            // Attempt to retrieve the templates configuration by page name.
            config = this.props.siteTemplates.templates.find(page => { return page.productLine === undefined && page.type === pageType });
        }

        if( zone !== null) {

            // Retrieve the templates configuration from the page zones.
            config = config.zones.find(obj => { return obj.zone === zone });
        } 

        return config;
    }
 }

```
#### Micro-App Loader
The micro-app-loader is responsible for mounting and unmounting micro-apps within the host. It also ensures that a bundle is only loaded one time if the same micro-app is mounted into the host multiple times.

```jsx
class MicroAppLoader extends PureComponent {

    // Create a placeholder to mount and unmount the micro app.
    placeholder = React.createRef();

    componentDidMount() {
        
        // Check to see if bundle for this micro-app has already been injected.
        if(window.loadedScripts !== undefined) {

            if(window[this.props.config.plugin.name] !== undefined && window.loadedScripts.indexOf(this.props.config.plugin.path) > -1) {

                // Render the micro app with props.
                window[this.props.config.plugin.name].mount(this.props, this.placeholder.current);
            }
        }
    }

    componentDidUpdate(prevProps) {

        if(prevProps !== this.props){

            // Update the micro app with new props.
            window[this.props.config.plugin.name].mount(this.props, this.placeholder.current);
        }
    }

    componentWillUnmount(){

        // Destroy the micro app.
        window[this.props.config.plugin.name].unmount(this.placeholder.current);
    }

    handleScriptCreate() {
        console.log(`script ${this.props.config.plugin.path} created`)
      }

      handleScriptError() {
        console.log(`script ${this.props.config.plugin.path} failed to load`)
      }
       
      handleScriptLoad() {

        // Verify script collection has been instantiated.
        if (window.loadedScripts === undefined) {
            window.loadedScripts = [];
        }

        // Add the new script to the collection.
        window.loadedScripts.push(this.props.config.plugin);

        console.log(`script ${this.props.config.plugin.path} loaded`)

        if (window[this.props.config.plugin.name] !== undefined) {

            // Render the micro app with props.
            window[this.props.config.plugin.name].mount(this.props, this.placeholder.current);
        } else {

            throw Error(`Unable to mount micro-app ${this.props.config.plugin.name}, window.${this.props.config.plugin.name} is not defined`)
        }
      }

    render() {

        let script;

        // Inject the bundle with a script tag.
        if(window.loadedScripts === undefined || window.loadedScripts.indexOf(this.props.config.plugin.path) === -1) {
            script = <Script url={this.props.config.plugin.path}
                             onCreate={this.handleScriptCreate.bind(this)}
                             onError={this.handleScriptError.bind(this)}
                             onLoad={this.handleScriptLoad.bind(this)} />
        } else{

            script = null;
        }

        return <div style={{width: '100%'}}>
                    {script}
                    <div style={{height: '100%'}} ref={this.placeholder}></div>
                </div>
    }
}
```

#### Zone

The zone component dynamically imports a component via the supplied plugin path and passes optional props into it. 

```jsx
import universal from 'react-universal-component'

class ZoneComponent extends Component{

    static propTypes = {
        config: object.isRequired
    }

    render() {
    
        let Component = null;

        const { config } = this.props;

        if(config != null) {

            Component = universal(import(`../../${config.plugin}`));

            return <Component {...this.props} {...config.props} config={config}/>
        }

       return null;
    }
 }
```
