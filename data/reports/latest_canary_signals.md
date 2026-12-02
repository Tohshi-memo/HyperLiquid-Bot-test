# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T00:37:29.973782+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1611` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0059` n `13`; crypto_alt avg `-0.1571` n `240`; crypto_major avg `-0.1705` n `8`; equity avg `0.0856` n `168`; fx avg `-0.0116` n `6`; index avg `0.0179` n `27`; metal avg `-0.0797` n `21`; unknown avg `-0.056` n `1264`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.3732` n `240`; crypto_major avg `-0.1276` n `8`; equity avg `0.1321` n `168`; fx avg `-0.023` n `6`; index avg `0.0748` n `27`; metal avg `-0.1307` n `21`; unknown avg `132.5831` n `1250`
- 4h: commodity avg `-0.0097` n `13`; crypto_alt avg `-1.456` n `240`; crypto_major avg `-1.1384` n `8`; equity avg `-0.8214` n `168`; fx avg `-0.028` n `6`; index avg `0.0227` n `27`; metal avg `-0.248` n `21`; unknown avg `4.2731` n `1196`
- 24h: commodity avg `1.209` n `13`; crypto_alt avg `0.349` n `240`; crypto_major avg `0.3692` n `8`; equity avg `2.1482` n `168`; fx avg `0.0719` n `6`; index avg `0.3024` n `27`; metal avg `-0.0293` n `21`; unknown avg `0.9986` n `1094`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.051`, n `668`, weak_sample_signal
