# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T17:37:46.641192+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0055` n `13`; crypto_alt avg `0.0327` n `240`; crypto_major avg `0.0211` n `8`; equity avg `-0.0023` n `206`; fx avg `0.0` n `6`; index avg `0.0027` n `27`; metal avg `-0.0003` n `21`; unknown avg `-0.1523` n `1371`
- 1h: commodity avg `0.0` n `13`; crypto_alt avg `-0.0993` n `240`; crypto_major avg `0.0287` n `8`; equity avg `-0.0582` n `206`; fx avg `0.0034` n `6`; index avg `-0.0017` n `27`; metal avg `0.003` n `21`; unknown avg `126.3872` n `1345`
- 4h: commodity avg `-0.0119` n `13`; crypto_alt avg `0.4181` n `240`; crypto_major avg `0.8282` n `8`; equity avg `0.0889` n `206`; fx avg `-0.0016` n `6`; index avg `0.0088` n `27`; metal avg `0.0413` n `21`; unknown avg `129.2031` n `1313`
- 24h: commodity avg `-0.0667` n `13`; crypto_alt avg `0.1658` n `240`; crypto_major avg `0.2656` n `8`; equity avg `0.3427` n `206`; fx avg `-0.0387` n `6`; index avg `0.0189` n `27`; metal avg `0.0777` n `21`; unknown avg `165.6203` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
