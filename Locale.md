## Locale
Locale sensitive applications should handle locale detection and content localization. For locale detection there are next options:

- `HeaderLocale` - request header `Accept-Language`
- `PathLocale` - locale code embedded into request path after servlet context: `http://host/site/en/index.htm`
- `CookieLocale` - locale code kept on cookies: experimental
- `UserLocale` - locale code is part of user profile managed by application code: experimental
 
`HeaderLocale` should be used only if `PathLocale` is not present.
 
A locale sensitive application should declare {@link js.web.LocaleFilter} into deployment descriptor. If application does not use locale settings, locale filter should not be declared. Locale filter is used by framework to detect if application is locale sensitive.

```
	<filter>
		<filter-name>locale-filter</filter-name>
		<filter-class>js.web.LocaleFilter</filter-class>
	</filter>
	<filter-mapping>
		<filter-name>locale-filter</filter-name>
		<url-pattern>/en/*</url-pattern>
		<url-pattern>/iw/*</url-pattern>
	</filter-mapping>
```

Locale filter mapping should declare all supported languages.

