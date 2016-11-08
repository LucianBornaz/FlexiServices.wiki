    
    <configuration>
      <system.serviceModel>

        <bindings>
          <basicHttpBinding>
            <binding name="Calculator_BasicHttpBinding"/>
          </basicHttpBinding>
        </bindings>

        <extensions>
          <behaviorExtensions>
            <add name="clientRealExceptionEndpointBehaviorExtension" 
                 type="FlexiServices.Client.RealExceptionBehaviorExtensionElement, FlexiServices.Client" />
          </behaviorExtensions>
        </extensions>

        <behaviors>
          <endpointBehaviors>
            <behavior name="Calculator_ClientBehaviour">
              <clientRealExceptionEndpointBehaviorExtension />
            </behavior>
          </endpointBehaviors>
        </behaviors>
   
        <client>
          <endpoint address="http://localhost:7777/Calculator.svc"
                    binding="basicHttpBinding"
                    bindingConfiguration="Calculator_BasicHttpBinding"
                    contract="FlexiServices.AcceptanceTests.Service.ICalculatorService"
                    behaviorConfiguration="Calculator_ClientBehaviour"/>
        </client>
      </system.serviceModel>
    </configuration>