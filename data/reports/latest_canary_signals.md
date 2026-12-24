# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T11:07:32.229737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `-0.0225` n `240`; crypto_major avg `-0.1594` n `8`; equity avg `0.0162` n `198`; fx avg `0.0048` n `6`; index avg `0.0076` n `27`; metal avg `-0.0187` n `21`; unknown avg `0.2416` n `1348`
- 1h: commodity avg `0.0692` n `13`; crypto_alt avg `-0.2247` n `240`; crypto_major avg `-0.2988` n `8`; equity avg `-0.0303` n `198`; fx avg `0.0057` n `6`; index avg `0.0014` n `27`; metal avg `-0.0084` n `21`; unknown avg `0.2132` n `1350`
- 4h: commodity avg `-0.0006` n `13`; crypto_alt avg `1.0223` n `240`; crypto_major avg `0.6012` n `8`; equity avg `0.3753` n `198`; fx avg `-0.0118` n `6`; index avg `0.003` n `27`; metal avg `-0.0413` n `21`; unknown avg `268.9736` n `1306`
- 24h: commodity avg `-0.3284` n `13`; crypto_alt avg `2.3366` n `240`; crypto_major avg `2.2731` n `8`; equity avg `1.8407` n `197`; fx avg `-0.0092` n `6`; index avg `0.0957` n `27`; metal avg `0.563` n `21`; unknown avg `23.9771` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
