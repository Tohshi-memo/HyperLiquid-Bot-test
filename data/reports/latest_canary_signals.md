# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T09:07:29.421361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.0094` n `240`; crypto_major avg `-0.1371` n `8`; equity avg `0.0003` n `169`; fx avg `-0.0015` n `6`; index avg `0.0026` n `27`; metal avg `0.0007` n `21`; unknown avg `-0.0001` n `1264`
- 1h: commodity avg `-0.0108` n `13`; crypto_alt avg `-0.173` n `240`; crypto_major avg `-0.5407` n `8`; equity avg `-0.0109` n `169`; fx avg `-0.001` n `6`; index avg `0.0018` n `27`; metal avg `0.0014` n `21`; unknown avg `0.2725` n `1228`
- 4h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.1047` n `240`; crypto_major avg `-0.1764` n `8`; equity avg `0.1074` n `169`; fx avg `-0.0089` n `6`; index avg `0.0167` n `27`; metal avg `-0.0123` n `21`; unknown avg `167.3226` n `1194`
- 24h: commodity avg `0.1956` n `13`; crypto_alt avg `0.6832` n `240`; crypto_major avg `1.0488` n `8`; equity avg `0.7154` n `169`; fx avg `0.0067` n `6`; index avg `0.0553` n `27`; metal avg `0.0537` n `21`; unknown avg `112.7874` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1523`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1459`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
