# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T08:22:26.483815+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.1606` n `240`; crypto_major avg `-0.3171` n `8`; equity avg `-0.077` n `169`; fx avg `0.0` n `6`; index avg `-0.0065` n `27`; metal avg `-0.0079` n `21`; unknown avg `0.3525` n `1234`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.2505` n `240`; crypto_major avg `-0.1404` n `8`; equity avg `0.0018` n `169`; fx avg `-0.0005` n `6`; index avg `0.0015` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.1202` n `1228`
- 4h: commodity avg `0.0101` n `13`; crypto_alt avg `0.5952` n `240`; crypto_major avg `0.95` n `8`; equity avg `0.3883` n `169`; fx avg `-0.0012` n `6`; index avg `0.0431` n `27`; metal avg `0.0147` n `21`; unknown avg `169.2482` n `1196`
- 24h: commodity avg `0.1668` n `13`; crypto_alt avg `0.5595` n `240`; crypto_major avg `1.3559` n `8`; equity avg `0.6581` n `169`; fx avg `0.0138` n `6`; index avg `0.0456` n `27`; metal avg `0.042` n `21`; unknown avg `112.1492` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.153`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
