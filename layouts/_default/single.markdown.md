# {{ .Title }}

{{ with .Params.author }}{{ . }}{{ else }}{{ site.Params.author.name }}{{ end }}{{ if eq .Section "posts" }} · {{ .PublishDate.Format "January 2, 2006" }}{{ end }}
Source: {{ .Permalink }}
{{ with .Description | default .Params.summary }}
> {{ . }}
{{ end }}
{{ with .Params.pdf }}{{ with resources.Get . }}
Full document (PDF): {{ (. | fingerprint "md5").Permalink }}
{{ end }}{{ end }}
{{ .RawContent | replaceRE `\]\((/[^)]*)\)` (printf "](%s$1)" (strings.TrimSuffix "/" site.BaseURL)) }}
