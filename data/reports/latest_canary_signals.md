# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T05:22:30.678296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.0` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.01` n `13`; crypto_alt avg `0.0076` n `240`; crypto_major avg `0.0672` n `8`; equity avg `-0.04` n `198`; fx avg `0.0` n `6`; index avg `-0.0067` n `27`; metal avg `0.0088` n `21`; unknown avg `0.3739` n `1364`
- 1h: commodity avg `0.021` n `13`; crypto_alt avg `0.1379` n `240`; crypto_major avg `0.2262` n `8`; equity avg `-0.0025` n `198`; fx avg `0.0048` n `6`; index avg `-0.0042` n `27`; metal avg `0.0159` n `21`; unknown avg `1.9074` n `1348`
- 4h: commodity avg `-0.0693` n `13`; crypto_alt avg `0.3114` n `240`; crypto_major avg `0.2209` n `8`; equity avg `-0.2165` n `198`; fx avg `-0.0006` n `6`; index avg `-0.0136` n `27`; metal avg `0.0144` n `21`; unknown avg `-0.3766` n `1338`
- 24h: commodity avg `-0.5043` n `13`; crypto_alt avg `2.499` n `240`; crypto_major avg `2.492` n `8`; equity avg `0.5826` n `198`; fx avg `0.0407` n `6`; index avg `-0.0078` n `27`; metal avg `0.0418` n `21`; unknown avg `1.3878` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1358`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1133`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0801`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.08`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0669`, n `669`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0634`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0583`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0581`, n `669`, weak_sample_signal
