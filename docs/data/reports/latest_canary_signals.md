# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T11:37:32.705942+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0104` n `13`; crypto_alt avg `0.028` n `240`; crypto_major avg `-0.0011` n `8`; equity avg `-0.0287` n `170`; fx avg `0.0` n `6`; index avg `-0.0053` n `27`; metal avg `0.0051` n `21`; unknown avg `0.6383` n `1290`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.0247` n `240`; crypto_major avg `0.2316` n `8`; equity avg `0.0313` n `170`; fx avg `0.0` n `6`; index avg `-0.0047` n `27`; metal avg `0.0074` n `21`; unknown avg `1.3543` n `1264`
- 4h: commodity avg `0.0206` n `13`; crypto_alt avg `0.1628` n `240`; crypto_major avg `0.2983` n `8`; equity avg `-0.0649` n `170`; fx avg `-0.0181` n `6`; index avg `-0.0104` n `27`; metal avg `0.0129` n `21`; unknown avg `1.7555` n `1162`
- 24h: commodity avg `0.0914` n `13`; crypto_alt avg `4.581` n `240`; crypto_major avg `6.06` n `8`; equity avg `3.0325` n `170`; fx avg `-0.0678` n `6`; index avg `0.2174` n `27`; metal avg `0.2743` n `21`; unknown avg `3.7294` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
