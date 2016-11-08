    <configuration>
        <system.serviceModel>

          <extensions>
            <behaviorExtensions>
              <add name="serviceRealExceptionBehaviourExtension"
                   type="FlexiServices.Service.RealExceptionHandlerElement, FlexiServices.Service" />
            </behaviorExtensions>
          </extensions>

          <behaviors>
            <serviceBehaviors>
              <behavior name="Calculator_ServiceBehaviour">
                <serviceRealExceptionBehaviourExtension/>
              </behavior>
            </serviceBehaviors>
          </behaviors>

          <services>
            <service name="FlexiServices.AcceptanceTests.Service.CalculatorService" 
                     behaviorConfiguration="Calculator_ServiceBehaviour">
              <endpoint address="http://localhost:7777/Calculator.svc"
                        binding="basicHttpBinding"
                        contract="FlexiServices.AcceptanceTests.Service.ICalculatorService"/>
            </service>
          </services>
        </system.serviceModel>
      </configuration>