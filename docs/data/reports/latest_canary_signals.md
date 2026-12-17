# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T05:37:31.062573+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `0.1383` n `240`; crypto_major avg `0.0457` n `8`; equity avg `0.0628` n `170`; fx avg `-0.0166` n `6`; index avg `0.0089` n `27`; metal avg `-0.0126` n `21`; unknown avg `-0.0028` n `1280`
- 1h: commodity avg `-0.0032` n `13`; crypto_alt avg `0.3077` n `240`; crypto_major avg `-0.0325` n `8`; equity avg `0.1315` n `170`; fx avg `-0.0257` n `6`; index avg `0.0173` n `27`; metal avg `0.0116` n `21`; unknown avg `-0.3416` n `1260`
- 4h: commodity avg `0.2614` n `13`; crypto_alt avg `1.8477` n `240`; crypto_major avg `0.412` n `8`; equity avg `0.7475` n `170`; fx avg `-0.0657` n `6`; index avg `0.0397` n `27`; metal avg `0.166` n `21`; unknown avg `0.513` n `1230`
- 24h: commodity avg `1.0879` n `13`; crypto_alt avg `1.4715` n `240`; crypto_major avg `0.2117` n `8`; equity avg `3.0178` n `170`; fx avg `-0.1489` n `6`; index avg `0.2455` n `27`; metal avg `0.1266` n `21`; unknown avg `1.795` n `1081`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0418`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0316`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0304`, n `668`, weak_sample_signal
