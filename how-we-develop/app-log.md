# Application logging <!-- omit in toc -->

## Structural logging

Each log entry should be traceable

1. When
2. Whom
3. What key parameters
4. What `correlation_id` to find related entries

## Searchable

Each log entry should be searchable

- Besides the `msg` attribute, provide key attributes for searching and filtering

## Log level

Set the log level properly for each entry

- This helps analysis and spotting abnormal behaviour

> You can log ad hoc for investigation, but use `debug` or `verbose` level

## Legal compliance

All log entries in the cluster are sent to DataDog (Europe) for [GDPR](https://www.wired.co.uk/article/what-is-gdpr-uk-eu-legislation-compliance-summary-fines-2018) compliance

## Log reference

Each log entry should:

- Have at least one key attribute to match the data
- Not have too many attributes (keep it under 10)

> Redact sensitive information such as passwords and JWT tokens

## Implementation

- [Pino](https://github.com/pinojs/pino) – A popular logging library for NestJS

## Reference

- [What is structured logging?](https://sematext.com/glossary/structured-logging)
