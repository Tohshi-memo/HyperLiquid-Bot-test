# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T21:07:34.786729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.0894` n `240`; crypto_major avg `0.0209` n `8`; equity avg `0.2919` n `170`; fx avg `-0.0024` n `6`; index avg `0.0168` n `27`; metal avg `0.0129` n `21`; unknown avg `1.037` n `1091`
- 1h: commodity avg `0.0281` n `13`; crypto_alt avg `-0.2154` n `240`; crypto_major avg `-0.084` n `8`; equity avg `0.5158` n `170`; fx avg `-0.0276` n `6`; index avg `-0.0` n `27`; metal avg `-0.0104` n `21`; unknown avg `3.9396` n `1079`
- 4h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.1268` n `240`; crypto_major avg `0.3541` n `8`; equity avg `0.5202` n `170`; fx avg `-0.0138` n `6`; index avg `-0.0028` n `27`; metal avg `0.0451` n `21`; unknown avg `2.3251` n `1079`
- 24h: commodity avg `-0.0456` n `13`; crypto_alt avg `-0.2011` n `240`; crypto_major avg `-0.6924` n `8`; equity avg `1.1957` n `170`; fx avg `-0.0621` n `6`; index avg `0.0758` n `27`; metal avg `-0.2627` n `21`; unknown avg `-0.2512` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
